# Naming-template starting points

These examples are starting points to recreate in the RenamerX template editor. They are not import files and do not promise that every field can be extracted from every file. Keep only fields supported by the evidence in your files.

## Research documents

### Keep papers with the same title and date distinct

Our two sample papers share the title *Harbor Maps*, a publication date of April 8 and a download date of June 11. With just **Date** and **Title**, our test produced the same suggestion for both files, `2026-04-08_Harbor-Maps-Comparison.pdf`. Adding **Creator** gave each paper a distinct name that included the author's full name.

1. Make copies of a few PDFs, including one without a byline.
2. In **Templates**, set **Filename format** to **Date**, **Creator**, **Title**, in that order. Choose English, `YYYY-MM-DD`, an underscore between fields and **Rename only**. [See the available template fields](https://renamerx.com/docs/customization/templates?utm_source=github&utm_medium=docs&utm_campaign=paper_check&utm_content=creator_field).
3. Paste this into **Custom AI prompt** for documents with a labeled byline.

> Use the Published date, the full name on the Author line, and the exact title on the first line. Ignore Downloaded and References. Leave Creator empty if there is no Author line.

We tested three fictional, text-based PDFs with the RenamerX 1.6.1 extraction and naming code and a local Qwen3.5-4B model. The suggestions below came from the model and filename formatter before any files were renamed.

| Byline in the PDF | Suggested filename |
| --- | --- |
| Author: Mira Vale | `2026-04-08_Mira-Vale_Harbor-Maps.pdf` |
| Author: Ellis Reed | `2026-04-08_Ellis-Reed_Harbor-Maps.pdf` |
| No byline | `2026-04-08_Harbor-Maps.pdf` |

**Review unsigned papers separately.** In an earlier run, we asked for a surname or `CHECK` when the author was missing. The model put `Harbor-Maps` in the creator field for the unsigned paper. Check the byline, publication date and duplicate suggestions against the PDFs before applying a batch. Scans and papers with multiple authors were outside this test.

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

### Check the whole name before sharing a folder with Windows users

Suppose you have a photo of an audio mixer's AUX panel. Removing the question mark from `AUX?.png` leaves `AUX.png`. Windows [reserves the name AUX even with an extension](https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file). A more descriptive name like `AUX-Panel.png` avoids that conflict.

Try this with one PNG in our [browser photo renamer](https://renamerx.com/tools/photo-renamer?utm_source=github&utm_medium=docs&utm_campaign=reserved_name&utm_content=aux_png).

1. Choose one photo. In **New name**, enter `AUX?` without the extension. The tool flags the question mark.
2. Remove the question mark. The warning changes because `AUX` is reserved.
3. Enter `AUX-Panel`. Check the preview for `AUX-Panel.png`, then select **Save renamed copy**.

This exercise checks a name you type in the browser. When using a desktop template, review the complete suggestions before applying them, especially when a missing field leaves just a short code.
