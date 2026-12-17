# vritimes-media

Public media host (GitHub Pages) for VRITIMES social posts scheduled through Repliz.
Repliz downloads each image, video and PDF from `https://azzadina.github.io/vritimes-media/<path>` at publish time,
so **do not delete or move files until their posts are published**.

Files are copied here by `automation/repliz/repliz.py` in the private repo `azzadina/VRITIMES`
(PNG slides are converted to JPEG for Instagram). Paths mirror that repo: `output/{CC}/<post folder>/…` and `reels/{CC}/<slug>/preview/…`.
