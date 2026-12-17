# Maintaining this CV

This repository is the reviewed publishing copy for Barry Quinn’s CV. Make substantive changes in the private research programme first, using its AGENTS.md, then review the local sync diff. Preserve any existing changes here and reconcile them before accepting replacements. Do not copy the master register, private evidence or platform plans into this repository.

- Check [the shared sections](sections/README.md) and `src/*.qmd` for the source of a claim. Update the master and the appropriate public source together. Treat biographies and tailored CV sources as publicly readable.
- Build the complete CV with `python3 scripts/build_cvs.py`. The optional `--all` also builds tailored versions for local review. Run `python3 scripts/deploy_local.py` for the final local website and root copies.
- Review output in HTML and PDF, check the download link and ensure `dist/` contains no tailored CVs, internal files or unpublished notes. Avoid editing generated HTML and PDF directly.
- A push to main triggers publication. Keep local work separate from publication and obtain user authorisation for a release. Check the website and PDF after deployment.
