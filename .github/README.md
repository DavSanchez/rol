# Rol

Contenido sobre juegos de rol: reseñas, clases variantes y recursos.

Sitio generado con [Emanote](https://emanote.srid.ca/) y publicado en GitHub Pages en [rol.davidslt.es](https://rol.davidslt.es).

## Running using Nix

To start the Emanote live server using Nix:

```sh
nix run
```

To build the static website via Nix:

```sh
nix build -o ./result
# Then test it:
nix run nixpkgs#nodePackages.live-server -- ./result
```

## GitHub Pages

GitHub Actions CI is responsible for deploying to GitHub Pages on pushes to `master`. See `.github/workflows/publish.yaml`.
