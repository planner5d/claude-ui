# Export the saved project and verify file receipt

## Native file transport

The native plugin uses the host `ui/download-file` API for binary exports and downloads. This applies to PDF/CAD, project documents, render images, AI Studio media, moodboards and materials. It sends file bytes and a filename through the verified panel; it does not expose session credentials or ask the model to fetch a private browser URL. The current inline handoff supports files up to 32 MiB. A host refusal, missing download support, timeout or larger file is an explicit failure, not user receipt. Keep generation success separate from this delivery result.

If the host cannot deliver the download, use Planner’s authenticated download or recovery action for the same saved artifact when available. A CAD ZIP without that recovery route remains unconfirmed. Keep its original IDs and recover the existing export before another submission.

## Check scope and access

Read `editorGetContext` and `editorGetExportCapabilities`. Confirm the requested project, floors, units, views, CAD format or PDF paper options and account access. Resolve a scene save or readiness error before submission. A correct subscription with stale access is a session problem. A disabled UI or missing provider does not prove a subscription denial.

## PDF

Use `editorOpenPdf`, `editorGetPdfConfiguration` and `editorConfigurePdf` for supported pages, floor plans, elevations, scale, paper size and orientation. Inspect the actual configuration. Submit once with `editorSubmitPdf` and follow the returned operation. Use `editorListPdfExports` to locate that task and its ready file. `success:false`, missing file or worker failure stays failed even when the wrapper operation completed.

Call `editorDownloadPdf` only for the completed task. Check the actual file or delivered native artifact: PDF signature, nonzero size, page count, requested floors/views, readable scale/title and no clipped content. If the host only reports a requested download, say receipt is unconfirmed. A read-only verification of the returned file URL can check content; it does not prove that the native panel delivered the file to the user.

## CAD ZIP

Use `export_planner5d_cad_file` in the connected native panel to create and open the original ZIP in the file viewer. It uses the existing native export, access, paywall and queue. A viewer receipt and a download to disk are separate outcomes. After an uncertain result, inspect the native export state before another submission.

Call `editorExportCad` with the exact advertised `dxf-2d` or `dwg-2d` format. Keep the page mounted until `editorGetOperation` returns the final result. Do not leave during reply-queue processing. Preserve the original operation ID; after uncertain admission inspect it before another export.

`completed` plus `download_requested` means the native export flow requested an archive download. It does not prove the user's host saved or exposed the ZIP. Require the host's saved/downloaded artifact, a usable native download link or an actual user-visible file before claiming delivery. Do not fabricate a public CAD URL: the current CAD queue path does not provide one.

Validate the ZIP with a standard archive reader: valid central directory, CRC check, nonempty member list and the requested `.dxf` or `.dwg` file. Inspect drawing signature, floors, units and measurable requested dimensions with an appropriate reader when available. Archive existence alone does not prove drawing fidelity. Never execute archive contents or overwrite user files while inspecting them.

If no archive is delivered, report “CAD generated; ZIP receipt in the native panel is unconfirmed” and retain the operation, format and filename. Complete independent requested work. Do not repeat finished generation indefinitely or treat an unrelated PDF-ready banner as CAD proof. The missing capability is recoverable file delivery and receipt, not another geometry generator.

## Other files and the final package

`editorExportDocument` requests a `.p5d` project download. Verify actual file receipt independently. For existing document/render downloads, use the returned native IDs/actions. Do not expose signed upload URLs, tokens, session tickets, credentials or private debug metadata in the final result.

A contractor package can contain an editable project, measured PDF/CAD drawing, quantities and presentation images. Verify each requested component separately. Construction dimensions come from native measured geometry and the source ledger; AI pixels cannot certify them. State any required professional review without claiming code compliance or engineering approval.
