# LiteratureLab

![LiteratureLab — 32 search queries · historical screening run](assets/overview.png)

[Portfolio](https://github.com/selected1x/portfolio) · [LinkedIn](https://www.linkedin.com/in/yavuzozata/)

## Which records still need a closer look?

One search across **32 queries** yielded 1,043 unique records. Of these, 946 included abstracts and 517 had PDF links. The groups overlap. A link alone does not establish full-text access. Use the two fictional records below to try a review decision and inspect the exported matrix.

Turkish-language Streamlit workspace to screen publication records, tag evidence, keep review notes and export a matrix. The review store checks a revision counter to avoid overwriting newer edits. Suggested tags require human review.

## Local demo

Run from this folder in a fresh Python environment.

```sh
python -m pip install -r requirements.txt
python demo.py
```

Set the LITERATURELAB_PASSWORD environment variable locally. On Windows with PowerShell 7, use the following commands.

```powershell
$env:LITERATURELAB_PASSWORD = Read-Host -MaskInput
python -m streamlit run app.py --server.address 127.0.0.1
```

Run demo.py once. It refuses to replace an existing arsiv.db. The demo does not include the original papers or user notes. Keep the review workspace local.

Developed with AI assistance.
