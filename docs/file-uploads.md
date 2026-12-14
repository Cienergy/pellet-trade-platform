# File uploads and Supabase storage (internal)

This page documents the active Supabase-backed upload flows for payment proof
and dispatch images. Use it when changing upload routes, storage buckets, or
the buyer/Ops workflows that depend on uploaded files.

## Source of truth

| Concern | Codepath |
| --- | --- |
| Buyer payment proof UI | `components/PayInvoiceForm.js` |
| Payment proof upload route | `pages/api/uploads/payment-proof.js` |
| Payment creation route | `pages/api/payments.js` |
| Ops dispatch UI | `pages/ops/orders.js` |
| Dispatch image upload route | `pages/api/uploads/dispatch-image.js` |
| Dispatch metadata route | `pages/api/ops/dispatch.js` |
| Dispatch timeline display | `pages/api/ops/dispatch-timeline.js`, `pages/ops/dispatch-timeline.js` |
| Invoice ownership checks | `lib/invoiceAccess.js` |

## Required storage setup

Set these server-side environment variables in local development and hosting:

```bash
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=...
```

Do not expose the service role key to the browser. The active upload routes read
only `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY`; bucket override variables
such as `SUPABASE_PAYMENT_BUCKET` are not used by these routes.

Create these Supabase Storage buckets with exact names:

| Bucket | Written by | Returned URL field | Expected visibility |
| --- | --- | --- | --- |
| `payment-proof` | `POST /api/uploads/payment-proof` | `proofUrl` | Public-read URL, or equivalent RLS that allows the returned public URL to load. |
| `dispatch-images` | `POST /api/uploads/dispatch-image` | `imageUrl` | Public-read URL, or equivalent RLS that allows timeline image links to load. |

Both upload routes call `getPublicUrl`, so private buckets require a code change
to use signed URLs before the app can show the uploaded file reliably.

## Buyer payment proof flow

1. `PayInvoiceForm` loads invoice details and calculates the remaining amount
   from verified payments.
2. Buyer selects an image or PDF and submits a multipart request to
   `POST /api/uploads/payment-proof` with:
   - `invoiceId`
   - `file`
3. The upload route requires a `BUYER` session, loads the invoice, and checks
   `buyerCanAccessInvoice(session, invoice)`.
4. The route writes the file to the `payment-proof` bucket using a generated
   key like `invoice_<invoiceId>_<timestamp>_<originalFilename>` and returns
   `{ "proofUrl": "..." }`.
5. The UI submits `POST /api/payments` with `invoiceId`, exact remaining
   `amount`, selected `mode`, and `proofUrl`.
6. `POST /api/payments` re-checks invoice ownership and rejects partial,
   excess, zero, or negative payment amounts.

Constraints:

- The payment proof route uses `formidable` with `bodyParser` disabled.
- The UI accepts `image/*` and `.pdf`; the route stores the uploaded MIME type
  but does not enforce a server-side file type allowlist.
- The file is read into memory before upload, so avoid very large proof files
  unless the route is changed to stream uploads or enforce size limits.
- If file upload succeeds but payment creation fails, the storage object is not
  automatically deleted.

## Ops dispatch image flow

1. Ops/Admin opens the batch dispatch modal in `pages/ops/orders.js`.
2. The UI requires an image file and submits multipart `POST
   /api/uploads/dispatch-image` with:
   - `batchId`
   - `file`
3. The upload route requires an `OPS` or `ADMIN` session. If Supabase env vars
   are missing or invalid, it returns `503` with a configuration error.
4. The route writes the image to the `dispatch-images` bucket using a generated
   key like `dispatch_<batchId>_<timestamp>_<originalFilename>` and returns
   `{ "imageUrl": "..." }`.
5. The UI sends that URL to `POST /api/ops/dispatch` as `dispatchImageUrl`
   along with optional committed/supplied MT and freight fields.
6. `POST /api/ops/dispatch` requires `dispatchImageUrl`, records
   `dispatchedAt`, sets `leftFromSiteAt` when absent, and persists dispatch
   image and freight metadata before the UI completes the batch.

Constraints:

- Dispatch image upload is mandatory in the normal Ops completion flow.
- The upload route defaults missing file MIME type to `image/jpeg`, but does
  not inspect file contents.
- `PATCH /api/ops/dispatch` can update committed/supplied MT or freight fields
  later without requiring a new image.

## Deprecated receipt endpoints

The legacy receipt routes at:

- `GET /api/payments/[paymentId]/receipt`
- `GET /api/invoices/receipts/[paymentId]`

return `410 Gone`. Use the in-app invoice, payment, and finance views instead
of adding new behavior to those endpoints.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| `File upload service not configured` from dispatch image upload | Set `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY`, ensure the URL starts with `http`, then redeploy or restart the dev server. |
| Supabase error says bucket is missing | Create the exact bucket name: `payment-proof` or `dispatch-images`. |
| Uploaded link opens as 403/404 | The route returns a public URL. Make the bucket public-read or change the route to issue signed URLs. |
| Buyer gets `Forbidden` on payment proof upload | Confirm the invoice belongs to the buyer's organization, either through its batch order or `Invoice.orgId` for standalone invoices. |
| Payment upload succeeds but `POST /api/payments` fails | Verify the submitted amount equals the invoice's remaining amount and the invoice is not already fully paid. |
| Receipt route returns `410` | This is expected; use the in-app payment and invoice views. |
