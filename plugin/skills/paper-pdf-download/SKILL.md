---
name: paper-pdf-download
description: Download academic paper PDFs (a citation list, a Markdown file of references, a DOI list, or a single paper) — fetch publisher PDFs through Claude in Chrome with KAIST library access, verify each PDF's front matter, rename to [Author][Year][Venue]-[Short_Title].pdf, file them into a new folder, and report what could not be obtained. Use whenever the user asks to download, collect or save paper PDFs.
when_to_use: '"논문 PDF 받아 줘", "PDF 저장", "참고문헌 PDF 모아 줘", "이 DOI 목록 다운로드", "prior art PDF", download papers, fetch the PDFs of a reference list.'
argument-hint: "[citation list, Markdown file, DOI list or one paper]"
---

# Academic paper PDF download

Download the published version of each paper in a list, verify it, name it consistently, and report gaps honestly.

## 0. Setup

1. **Read the list.** Extract per item: authors, year, title, venue, DOI if given. Count the items and tell the user the number.
2. **Get filesystem access to `~/Downloads`** so files can be listed, inspected and renamed with bash instead of a file manager or computer use. In Claude Code the shell already reads it; in Cowork call `request_cowork_directory` with `~/Downloads`. Never use computer use for file handling.
3. **Create a new folder** under `~/Downloads/` for this batch (name it after the list, e.g. `prior_art_004`, `bib_missing_pdfs`). Chrome always saves into `~/Downloads`; move files into the folder afterwards.
4. **Connect Claude in Chrome.** Load the tools in one ToolSearch call. If `tabs_context_mcp` says not connected, call `list_connected_browsers`; if it is empty, ask the user to open the Claude side panel in Chrome and sign in with the same account. Do not fall back silently.
5. **Classify items by source** and plan the order: open access first, then subscription publishers, then problem publishers. Before starting, work out every domain the downloads will come from and ask the user to allow the new ones, using the exact message format in "Automatic-download permission request" below.

## 1. Institutional access (KAIST)

- **Check access first** with one paper: on IEEE look for "Access provided by: Korea Advanced Inst of Science & Tech - KAIST"; on AIAA look for "Full Access" vs. "Institution Login". If one test download fails with 403 or the page shows a login prompt, stop and tell the user — do not burn through the list.
- **Library proxy (works off campus):** hostname rewrite, dots → dashes + `.libra.kaist.ac.kr`.
  - `ieeexplore.ieee.org` → `ieeexplore-ieee-org.libra.kaist.ac.kr`
  - `arc.aiaa.org` → `arc-aiaa-org.libra.kaist.ac.kr`
  - `journals.sagepub.com`, `onlinelibrary.wiley.com`, `ietresearch.onlinelibrary.wiley.com`, `dl.acm.org`, `www.cambridge.org`, `www.worldscientific.com` work the same way.
- **When a proxied host errors or loops** (Springer's IdP redirect, Cambridge, ACM), open a proper proxy session with the library's direct-input form: navigate to `https://library.kaist.ac.kr/rsrchLrnSport/eResource.do`, then run in that tab
  `document.getElementById('input_url').value='<publisher URL>'; fn_goUrl(2);`
  A new tab opens via `libra.kaist.ac.kr/_Lib_Proxy_Url/...`; wait a few seconds and continue in that tab.
- "도메인 미등록 사이트로 접속할 수 없습니다" from the proxy means the publisher is not covered (e.g. Emerald, IET Digital Library). Report it as needing interlibrary loan (상호대차).
- On campus, direct publisher URLs also work, but the proxy has been more reliable.

## 2. Download technique

Inside a page on the **same origin** as the PDF, run:

```js
window.__dl = async (url, name)=>{
  try{ const r=await fetch(url,{credentials:'include'}); const b=await r.blob();
    const h=new Uint8Array(await b.slice(0,5).arrayBuffer());
    if(String.fromCharCode(...h)!=='%PDF-') return {ok:false, size:b.size, status:r.status};
    const a=document.createElement('a'); a.href=URL.createObjectURL(b); a.download=name; document.body.appendChild(a); a.click();
    setTimeout(()=>{URL.revokeObjectURL(a.href); a.remove();},60000);
    return {ok:true, size:b.size};
  }catch(e){ return {ok:false, err:String(e).slice(0,90)}; }
};
```

Always check the `%PDF-` magic bytes — a 200 response is often an HTML login or challenge page. Use temporary names like `tmp_<id>_<Author><Year>.pdf`. Cross-origin fetches fail, so navigate to the publisher page first. The JS tool redacts output that looks like query strings or tokens; return only short fields.

**Publisher PDF endpoints**

| Publisher | Find ID | PDF path |
|---|---|---|
| IEEE Xplore | `POST /rest/search` with `{queryText, rowsPerPage, returnType:'SEARCH', highlight:false, returnFacets:['ALL']}` → `articleNumber` | `/stampPDF/getPDF.jsp?tp=&arnumber=<n>&ref=` |
| AIAA ARC | DOI | `/doi/pdf/<doi>`; if 404 try `/doi/pdfplus/<doi>` |
| Springer | DOI | `/content/pdf/<doi>.pdf` (journals, chapters, whole books) |
| Wiley / Hindawi / IET-on-Wiley | DOI | `/doi/pdfdirect/<doi>` |
| SAGE | DOI | `/doi/pdf/<doi>` |
| Taylor & Francis | DOI | `/doi/pdf/<doi>?download=true` |
| World Scientific | DOI | `/doi/pdf/<doi>`; if "No Access", see notes |
| ACM DL | `/action/doSearch?AllField=<title>` → `/doi/10.1145/...` | `/doi/pdf/<doi>` |
| Cambridge Core | article page | the "Save PDF" link's `href` |
| arXiv | id | `/pdf/<id>` |
| PMLR | volume/key | `/v<vol>/<key>/<key>.pdf` |
| OpenReview | forum id | `/pdf?id=<id>` |
| NeurIPS | year index page → hash | `/paper_files/paper/<year>/file/<hash>-Paper.pdf` |
| JMLR | page | `/papers/volume<v>/<id>/<id>.pdf` |
| Project Euclid | DOI | `/journalArticle/Download?urlId=<url-encoded DOI>` |
| RSS proceedings | index page | `/rssNN/pXX.pdf` |
| CVF open access | html page | the `.pdf` link on the page |
| MDPI | DOI → `/ISSN/vol/issue/art` | **navigate** the tab to `/…/pdf` — Chrome saves it natively (fetch is blocked) |
| DSpace 7 repositories | item page | `/server/api/core/bitstreams/<uuid>/content` |
| Mathnet.ru | issue contents page → paper id | the paper page's full-text link |
| International Press (link.intlpress.com) | DOI page | click "Read full text", then the PDF viewer's download button |

**Resolving DOIs:** query Crossref from a browser tab on a CORS-friendly page (e.g. navigate to `https://api.crossref.org/works?rows=1`) with `query.bibliographic=<title + first author>`; use `alternative-id` for Elsevier PIIs. Retry on empty responses.

**Pacing:** wait 3–4 s between IEEE downloads and 4–6 s between AIAA downloads, in batches of 3–4. IEEE answers bulk fetching with 202 (empty), then access blocks; AIAA answers with tiny 200/403 bodies. If that happens, switch to other publishers and come back later.

## 3. Chrome blockers

1. **"Ask where to save each file"** must be off (`chrome://settings/downloads`), otherwise a Save As dialog blocks everything.
2. **Automatic downloads are allowed per site.** Blob downloads from a new origin are silently dropped even though the script reports `ok:true`. Whenever a download will come from a domain that may not be allowed yet — at setup, and again any time a new domain (author page, repository, OA site, new publisher) comes up mid-run, or a download is found missing from the folder — send the permission request below.
3. **Always verify arrival** with `ls -lt ~/Downloads | head` after each publisher batch. Never report a download as done from the script result alone.
4. When a PDF only opens inside an in-page or Chrome PDF viewer, click the viewer's download button.

### Automatic-download permission request (use this format every time)

Every request must contain both of these, so the user can copy and paste them directly:

1. The settings address on its own line in a code block:

   ```
   chrome://settings/content/automaticDownloads
   ```

2. The site patterns in a separate code block, **one pattern per line, nothing else on the line** (no bullets, numbers, comments or trailing text), in the form `[*.]domain.tld` using the registrable domain:

   ```
   [*.]roboticsproceedings.org
   [*.]thecvf.com
   ```

Then a one-line instruction: open the address, under "허용" (Allowed) click "추가" (Add), paste each line, and tell me when it's done. If useful, add a short list after the code blocks saying which paper each domain is for, but never mix that text into the code blocks. List only domains not already allowed in this run; when unsure, include it. Wait for the user's confirmation before downloading from those domains.

Domains commonly needed: `[*.]libra.kaist.ac.kr`, `[*.]ieee.org`, `[*.]springer.com`, `[*.]aiaa.org`, `[*.]wiley.com`, `[*.]sagepub.com`, `[*.]acm.org`, `[*.]cambridge.org`, `[*.]mdpi.com`, `[*.]arxiv.org`, `[*.]tandfonline.com`, `[*.]projecteuclid.org`, `[*.]mlr.press`, `[*.]openreview.net`, `[*.]neurips.cc`, `[*.]jmlr.org`, `[*.]roboticsproceedings.org`, `[*.]thecvf.com`, `[*.]intlpress.com`, `[*.]mathnet.ru`, `[*.]dtic.mil`.

## 4. Sources that need the user

- **ScienceDirect (Elsevier, incl. IFAC)**: the PDF endpoint returns a challenge page to scripts even through the proxy, and the signed URL is single-use. Do not retry repeatedly — it triggers Cloudflare blocks and CAPTCHAs. Give the user direct article links (`https://www.sciencedirect.com/science/article/pii/<PII>`) and ask them to click Download PDF.
- **Any CAPTCHA / "Verify you are human"** (SAGE direct, ScienceDirect): never solve it. Use the proxy, find an author or repository copy, or ask the user.
- **Paywalled with no subscription**: look for an author's accepted manuscript (personal page, university repository, ETH/Imperial/MIT DSpace) via WebSearch, and mark it `_AAM` in the filename, noting that page numbers differ from print.
- **User-purchased e-reader pages** (e.g. World Scientific `epdf`): read the tab's network requests; the reader loads the real PDF from a `/doi/pdfdirect/...?hmac=...` URL, which can be fetched while fresh. "Print document" exports are page images — avoid them.
- **Commercial textbooks / monographs and theses behind paywalls**: do not try to obtain them. Report them as library loan or purchase items. Theses are often open access in university repositories — check first.
- **Chinese-language journal items identified only by ResearchGate IDs**: check Crossref; if absent, report CNKI/ILL as the route and offer English papers from the same group as substitutes, clearly labelled as substitutes.
- Site maintenance (DTIC, Mathnet.ru): report and retry later.

## 5. Verify and rename

Never trust the citation list for authorship — search engines and lists often get initials or first authors wrong.

1. Extract embedded metadata and first-page text:
   ```bash
   python3 -I - <<'EOF'
   from pdfminer.pdfparser import PDFParser
   from pdfminer.pdfdocument import PDFDocument
   from pdfminer.high_level import extract_text
   import glob,re
   for fn in sorted(glob.glob('tmp_*.pdf')):
       with open(fn,'rb') as f:
           for info in PDFDocument(PDFParser(f)).info:
               for k in ('Title','Author','Subject'):
                   if k in info and info[k]: print(fn,k,str(info[k])[:120])
       print(fn, re.sub(r'\s+',' ',extract_text(fn,page_numbers=[0])[:250]))
   EOF
   ```
   (`pip install pdfminer.six --break-system-packages` if missing.) If the PDF has no usable text, check the publisher page or Crossref.
2. Name files `[FirstAuthorSurname][Year][VenueAbbrev]-[Short_Title].pdf`, using the printed-issue year: e.g. `Nardone1981TAES-…`, `Mellinger2011ICRA-…`, `Hassoun1995PhD-…`. Use a short venue token (TAES, TAC, JGCD, IJRR, TRO, RAL, ICRA, IROS, CDC, Automatica, Sensors, arXiv, Springer…). Add `b` for a second paper by the same author in the same year and venue, and `_AAM` for accepted manuscripts.
3. Move the files into the batch folder with `mv`. Do not delete user files; if duplicates appear, list them and let the user remove them.
4. Confirm the count in the folder.

## 6. Report

Answer concisely, in the user's language:
- How many papers out of how many, and the folder.
- A table of what was obtained (priority-ordered if the list had priorities).
- Each item not obtained, with the reason and next step (user click, ILL, purchase, retry later).
- Bibliographic corrections found in the front matter (wrong first author, missing DOI, venue/volume/pages, Engineering Note vs. full paper, Russian original, etc.).
- If the list came from a Markdown file the user maintains, offer to append an acquisition-run section to it (don't edit their tables in place without asking).

