# old-photos-laravel

Help for working out who is in an unlabelled family photo.

## Before you publish

- [ ] You replaced `YOURCODE` with your referral code
- [ ] The page tells visitors to use their own photos or have permission
- [ ] You read the provider's terms

## Setup

- `composer require` this package (or add it as a path repository).
- Set `FACESEEK_REF` in `.env`.
- Use the directive in a Blade view.

```bash
# resources/views/example.blade.php shows both directives
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Check it works

- [ ] The widget renders
- [ ] The "Powered by FaceSeek" line is visible
- [ ] Auto-discovery reads `composer.json`; run `composer dump-autoload` after adding the package.

## More

See https://faceonlive.com/face-search-online/ for FaceOnLive's online face search, which this project complements.

Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

MIT
