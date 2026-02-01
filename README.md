#

Assuming your `kokkos.github.io` is in a directory of the same name

```bash
docker build -t kokkos-github-io-docker:latest .

docker run --rm -it \
  -v ${PWD}/kokkos.github.io:/src \
  -v ${PWD}/public:/src/public \
  kokkos-github-io-docker:latest

python3 -m http.server -d public
```