# Naming-template starting points

These examples are starting points to recreate in the RenamerX template editor. They are not import files and do not promise that every field can be extracted from every file. Keep only fields supported by the evidence in your files.

## Research documents

```text
{date}-{title}-{source}
```

Useful for papers, reports, course materials, and reference documents. Prefer an ISO-style date and keep the title concise enough to remain readable in Finder and File Explorer.

Example:

```text
2026-08-24-local-first-software-ink-and-switch.pdf
```

## Invoices and receipts

```text
{date}-{organization}-{type}-{identifier}
```

Useful when invoices need to sort chronologically and remain searchable by vendor and invoice number.

Example:

```text
2026-08-24-acme-invoice-inv-1042.pdf
```

### Try a small batch

[Get three fictional invoices and example filenames](https://renamerx.com/blog/rename-invoice-files?utm_source=github&utm_medium=referral&utm_campaign=invoice_practice&utm_content=template_guide#practice-invoices). For this exercise, choose the issue date, supplier and invoice number as your three fields. Use underscores between fields and keep the hyphen inside each invoice number.

| File | What to check before applying the rename |
| --- | --- |
| `invoice.pdf` | Compare the issue date with the payment deadline. Which one would you sort by? |
| `export.pdf` | Keep the invoice number, even when a purchase order number appears next to it. |
| `scan_003.pdf` | Zoom in on the scan and check the leading zero in the number. |

Expand **Check name** on the sample page to compare your preview with the reference names. AI suggestions can vary. Correct any differences before applying changes.

## Client deliverables

```text
{project}-{title}-{status}-{version}
```

Use controlled terms for `status` so names do not drift between `final`, `approved`, `done`, and similar words.

Example:

```text
atlas-campaign-landing-page-approved-v03.png
```

## Photos and screenshots

```text
{date}-{project}-{subject}-{location}
```

Keep location optional when GPS or visual evidence is missing. Avoid asking AI to invent a value solely to fill the template.

Example:

```text
2026-08-24-renamerx-template-editor-shanghai.png
```

## Rename a video and keep its audio and subtitles together

A clip called `DJI_0042.MP4` can share its name with a separate recording and captions. Try a `{title}` template on copies before importing footage into your editor.

[Try the four-file example and check your result](https://renamerx.com/docs/customization/templates?utm_source=github&utm_medium=referral&utm_campaign=clip_practice&utm_content=sidecar_guide#rename-a-video-and-its-sidecar-files). The 13 KB practice ZIP includes a three-second test clip, a WAV and two subtitle files.

In RenamerX 1.6.1, turn on **Rename related files** in the template, then add only the MP4 to Batch Rename. If you use `Color-Bars` as the title, the matching WAV and SRT follow it. `DJI_0042.en.srt` keeps its name because of the extra `.en`. Keep the applied record so you can try **Undo**.

## Safer template design

- Start with two or three fields and add more only when they improve search or sorting.
- Use one separator consistently.
- Prefer ISO-style dates such as `YYYY-MM-DD`.
- Use controlled terms for fields with a limited vocabulary.
- Review collision handling and filename length on a small batch.
- Keep Review First enabled until the template produces predictable results.
