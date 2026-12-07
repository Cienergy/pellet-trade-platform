# File uploads (internal)

This page documents the Supabase-backed upload paths used by payment proof and
dispatch workflows. Treat it as the engineering and operations reference when
changing upload routes, bucket setup, or the buyer/Ops forms that depend on
uploaded files.

## Source of truth

| Concern | Codepath |
| --- | --- |
| Payment proof upload API | `pages/api/uploads/payment-proof.js` |
| Buyer payment form | `components/PayInvoiceForm.js` |
| Payment record creation | `pages/api/payments.js` |
| Payment verification | `pages/api/payments/[paymentId]/verify.js` |
| Dispatch image upload API | `pages/api/uploads/dispatch-image.js` |
| Ops dispatch form | `pages/ops/orders.js` |
| Dispatch metadata persistence | `pages/api/ops/dispatch.js` |
| Dispatch timeline image display | `pages/api/ops/dispatch-timeline.js` |
| Storage fields | `prisma/schema.prisma` (`Payment.proofUrl`, `OrderBatch.dispatchImageUrl`) |

## Architecture

- Upload API routes disable the default Next.js body parser and parse
  `multipart/form-data` with `formidable`.
- Files are read on the server and uploaded with the Supabase service-role key.
  The browser never receives the service key.
- Supabase bucket names are hard-coded:
  - `payment-proof` for buyer payment proof.
  - `dispatch-images` for Ops dispatch images.
- The application persists only the returned public URL:
  - `Payment.proofUrl` stores the buyer proof URL.
  - `OrderBatch.dispatchImageUrl` stores the dispatch image URL.
- Object names include the entity id, current timestamp, and original filename:
  - `invoice_<invoiceId>_<timestamp>_<originalFilename>`
  - `dispatch_<batchId>_<timestamp>_<originalFilename>`

## Required environment and buckets

Set these server-side environment variables anywhere uploads are expected to
work:

```bash
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=...
```

Create both Supabase Storage buckets with exact names:

| Bucket | Used by | Read behavior |
| --- | --- | --- |
| `payment-proof` | Buyer proof upload before payment submission | Public URL is stored for Finance review. |
| `dispatch-images` | Ops/Admin dispatch image upload | Public URL is shown on dispatch timelines. |

The current routes do not provide a local filesystem fallback. Non-upload
workflows can run without Supabase, but payment submission and dispatch
completion through the UI require working storage configuration.

## Buyer payment proof workflow

1. The buyer opens an invoice in the UI.
2. `components/PayInvoiceForm.js` calculates the remaining amount from verified
   payments and locks the amount input to that exact value.
3. The buyer selects a proof file. The UI accepts images and PDFs
   (`accept="image/*,.pdf"`).
4. The form posts `multipart/form-data` to `POST /api/uploads/payment-proof`
   with:

   ```text
   invoiceId=<invoice id>
   file=<image or PDF>
   ```

5. The upload route requires a `BUYER` session, loads the invoice, and checks
   `buyerCanAccessInvoice` so buyers can upload proof only for invoices in
   their organization.
6. The route uploads the file to `payment-proof` and returns:

   ```json
   { "proofUrl": "https://..." }
   ```

7. The form then posts JSON to `POST /api/payments`:

   ```json
   {
     "invoiceId": "invoice-id",
     "amount": 12345.67,
     "mode": "NEFT",
     "proofUrl": "https://..."
   }
   ```

8. `pages/api/payments.js` re-checks invoice access and exact remaining amount,
   then creates an unverified `Payment`. Finance/Admin verification happens
   later through `POST /api/payments/[paymentId]/verify`.

Example request shape for local debugging:

```bash
curl -X POST http://localhost:3000/api/uploads/payment-proof \
  -H "Cookie: <buyer session cookie>" \
  -F "invoiceId=<invoice id>" \
  -F "file=@./proof.pdf"
```

## Ops dispatch image workflow

1. Ops/Admin starts the dispatch-and-complete flow from `pages/ops/orders.js`.
2. The UI requires a dispatch image before it submits the workflow.
3. The form posts `multipart/form-data` to
   `POST /api/uploads/dispatch-image` with:

   ```text
   batchId=<batch id>
   file=<image>
   ```

4. The upload route requires an `OPS` or `ADMIN` session, uploads the file to
   `dispatch-images`, and returns:

   ```json
   { "imageUrl": "https://..." }
   ```

5. The UI posts the returned `imageUrl` plus dispatch metadata to
   `POST /api/ops/dispatch`.
6. `pages/api/ops/dispatch.js` requires `dispatchImageUrl`, sets
   `dispatchedAt`, stores the URL, sets `leftFromSiteAt` when absent, and saves
   optional committed/supplied MT and freight fields.
7. The UI then calls `PATCH /api/batches/[batchId]/complete`, which marks the
   batch complete and may close the parent order when all batch quantities meet
   the requested order quantity.

Example request shape for local debugging:

```bash
curl -X POST http://localhost:3000/api/uploads/dispatch-image \
  -H "Cookie: <ops or admin session cookie>" \
  -F "batchId=<batch id>" \
  -F "file=@./dispatch.jpg"
```

## Constraints and current behavior

- Upload endpoints accept only `POST`; other methods return `405`.
- Auth and role gates are enforced before upload handling:
  - Payment proof: `BUYER` only.
  - Dispatch image: `OPS` or `ADMIN`.
- Server-side MIME and file-size validation is minimal. The UI narrows payment
  proof selection to images/PDFs, but direct API callers can still send other
  files unless additional validation is added.
- Upload happens before the domain record is updated. If the later payment or
  dispatch API call fails, the Supabase object may be orphaned.
- The dispatch upload route does not check whether `batchId` exists; batch
  existence is validated by `POST /api/ops/dispatch`.
- Public buckets mean anyone with the generated URL can view the uploaded file.
  Do not expose the service-role key to client code, and avoid relying on
  private filenames for security.

## Troubleshooting

| Symptom | Likely cause | What to check |
| --- | --- | --- |
| `401 Unauthorized` | Missing or expired session | Log in again and confirm cookies are sent with `credentials: "include"` or the `Cookie` header. |
| `403 Forbidden` | Wrong role or buyer org mismatch | Use a BUYER for payment proof, OPS/ADMIN for dispatch image, and confirm buyer invoice ownership. |
| Dispatch upload returns `503` | Supabase env vars missing or invalid | Set `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` server-side and redeploy/restart. |
| Upload returns a Supabase error such as bucket not found | Bucket is missing or name differs | Create `payment-proof` and `dispatch-images` with exact names. |
| Upload succeeds but "View image" or proof link fails | Bucket is not publicly readable | Make the bucket public or configure storage policy compatible with `getPublicUrl`. |
| Payment submission fails after upload | Amount mismatch or invoice already paid | `POST /api/payments` requires the amount to exactly equal remaining invoice balance. |
| Dispatch modal cannot complete | No dispatch image selected | Select an image; the UI disables completion until a file is present. |
