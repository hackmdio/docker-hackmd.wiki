## Rationale
In poor or unavailable Internet access environments the page will delay or fail to render properly.  Local resources are preferable in such cases.

## Solution
1. Set and export `HMD_USECDN` environment variable with value `false` by editing docker-compose.yml and add `HMD_USECDN=false` under services: app: environment
1. Run `docker-compose up` to recreate the container

## Reference
* [Wishlist: Provide external resources(Mathjax etc.) locally · Issue #38 · hackmdio/docker-hackmd](https://github.com/hackmdio/docker-hackmd/issues/38)
* [Environment variables (will overwrite other server configs) - hackmdio/hackmd: HackMD Community Edition - Realtime collaborative markdown notes on all platforms.](https://github.com/hackmdio/hackmd#environment-variables-will-overwrite-other-server-configs)
* [Wishlist: Provide external resources(Mathjax etc.) locally · Issue #38 · hackmdio/docker-hackmd](https://github.com/hackmdio/docker-hackmd/issues/38)