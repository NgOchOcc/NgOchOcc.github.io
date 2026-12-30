# Ngoc Luu — Academic Portfolio

Open `index.html` locally or run `python3 -m http.server 8000` and visit http://localhost:8000.

The homepage uses inline CSS and local files. Edit the news and publication entries directly in `index.html`. The CV link opens `cv/latest_version.pdf`.

To refresh the standalone copy in `dist/` after editing the homepage or CV, run

```sh
sed 's|cv/latest_version.pdf|assets/Ngoc_Luu_Resume.pdf|' index.html > dist/index.html
cp cv/latest_version.pdf dist/assets/Ngoc_Luu_Resume.pdf
cp 404.html dist/
```
