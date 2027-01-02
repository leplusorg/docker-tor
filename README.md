# TOR

Run TOR conveniently from a multi-platform Docker container.

[![Dockerfile](https://img.shields.io/badge/GitHub-Dockerfile-blue)](tor/Dockerfile)
[![Docker Build](https://github.com/leplusorg/docker-tor/actions/workflows/docker-build-push.yml/badge.svg?branch=main)](https://github.com/leplusorg/docker-tor/actions?query=workflow:"Docker"+branch:main)
[![Docker Stars](https://img.shields.io/docker/stars/leplusorg/tor)](https://hub.docker.com/r/leplusorg/tor)
[![Docker Pulls](https://img.shields.io/docker/pulls/leplusorg/tor)](https://hub.docker.com/r/leplusorg/tor)
[![Docker Version](https://img.shields.io/github/v/release/leplusorg/docker-tor?sort=semver)](https://hub.docker.com/r/leplusorg/tor)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/8752/badge)](https://www.bestpractices.dev/projects/8752)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/leplusorg/docker-tor/badge)](https://securityscorecards.dev/viewer/?uri=github.com/leplusorg/docker-tor)

## Usage

### To use the containerized TOR proxy from your host machine

The simplest way to launch a TOR proxy using this container accessible
from your host machine only is to use the following command:

```bash
docker run --rm -p 127.0.0.1:9050:9050 -e SOCKS_HOSTNAME=0.0.0.0 leplusorg/tor
```

If you want the TOR proxy to be reachable from other machines on your
network (i.e. share it), you can run:

```bash
docker run --rm -p 0.0.0.0:9050:9050 -e SOCKS_HOSTNAME=0.0.0.0 leplusorg/tor
```

Then make sure that your firewall rules allow remote connection to
your port 9050.

Once the Docker container has finished starting, you can test it with the following command:

```bash
curl -fsSL --socks5 localhost:9050 --socks5-hostname localhost:9050 https://check.torproject.org/api/ip
```

### To use the containerized TOR proxy from other containers

In that use case, you can use `docker compose` with a compose file
similar to this (where `bar`'s definition should be replaced by the
container that you actually want to run using TOR):

```YAML
---
version: "3.8"

services:
  tor:
    image: leplusorg/tor:latest
    environment:
      - SOCKS_HOSTNAME=0.0.0.0
  bar:
    image: foo/bar:latest
    links:
      - tor
    environment:
      - ALL_PROXY=socks5://tor:9050
```

Note that ALL_PROXY is not always honored by applications so depending
on the container that you are running, you should read its
documentation to figure out the proper way to tell it to use
`tor:9050` as a proxy. If this is misconfigured, everything might look
like it's working but the TOR proxy is not actually being used!

### To use the containerized TOR proxy in a GitHub Actions workflow

You can run the proxy as a
[service container](https://docs.github.com/en/actions/use-cases-and-examples/using-containerized-services/about-service-containers)
of a job, and then point the job's steps at it:

```yaml
jobs:
  fetch:
    runs-on: ubuntu-latest
    permissions: {}
    services:
      tor:
        image: leplusorg/tor:4.9.18-0@sha256:7641418e5a7cae5e508e9fa510052f850e3e341f49486d3c26da256d28d48875
        env:
          SOCKS_HOSTNAME: 0.0.0.0
        ports:
          - 9050:9050
        # The runner waits for the image's health check (a request through
        # TOR) to pass before running the steps. Check more often than the
        # default so the job starts as soon as TOR has bootstrapped.
        options: >-
          --health-interval 10s
          --health-timeout 10s
          --health-retries 12
    steps:
      - name: Check that the traffic goes through TOR
        run: curl -fsSL --socks5-hostname localhost:9050 https://check.torproject.org/api/ip
```

If the job itself runs in a container (with `container:`), the proxy is
reachable at `tor:9050` instead and the `ports` mapping is not needed.

Pin the image by digest as above, so that the service always runs the image
you reviewed, and update the pin when a new release is published (Renovate
can do this automatically).

## Configuration

### Torrc

The configuration file used by TOR in this container is
`/et/tor/torrc` but it is generated on startup by the script
`tor-wrapper.sh` using the `torrc.template` file. The file is based on
the `torrc.sample` configuration that comes with TOR. But some
configuration options have been made configurable using OS environment
variables. You can set a custom value for these variables for example
using the `-e` option of Docker. Below are the variables currently
available:

| Variable name  | Usage                                                           | Default      |
| -------------- | --------------------------------------------------------------- | ------------ |
| DATA_DIRECTORY | The data directory.                                             | /var/lib/tor |
| LOG_LEVEL      | The logging level.                                              | notice       |
| LOG_FILE       | The log file or device.                                         | stdout       |
| SOCKS_HOSTNAME | The SOCKS hostname.                                             | 127.0.0.0.1  |
| SOCKS_PORT     | The SOCKS port.                                                 | 9150         |
| TORRC_APPEND   | A block of configuration appended at the end of the torrc file. |              |

Note that the defaults are the same as TOR's default if the
configuration option is not set.

You can use the `-m` option of Docker to mount a custom template in the
image at `/etc/tor/torrc.template`. The templating engine
(`envsubst`) will only replace specific environment variables in the
template. These are controlled by the environment variable
`SHELL_FORMAT` (the default list is
`${DATA_DIRECTORY},${LOG_LEVEL},${LOG_FILE},${SOCKS_HOSTNAME},${SOCKS_PORT}`). If
you create a custom template with extra variables in it, you can set
your own list using the environment variable `SHELL_FORMAT` or you can
just append the extra variables to the existing list using the
environment variable `SHELL_FORMAT_EXTRA`. Be careful to escape the
`$` characters since you don't want them to be interpolated when
defining `SHELL_FORMAT` or `SHELL_FORMAT_EXTRA`.

The out-of-the-box torrc.template also loads any file in the
`/etc/torrc.d/` directory with the `.conf` extension so you can
mount your custom torrc configuration file(s) there. This is similar
to the `TORRC_APPEND` environment variable but using files instead.

If you set the `SKIP_TEMPLATE` variable to `true`, the whole
templating logic will be disabled and the configuration file
/etc/tor/torrc will be used. In that case you must provide that file
by mounting it (or adding it to your custom image built from this
one). Otherwise TOR will refuse to start with the following messages:

```Text
[warn] Unable to open configuration file "/etc/tor/torrc".
[err] Reading config failed--see warnings above
```

### Permissions

By default `tor-wrapper.sh` will adjust the permissions on the data
directory to avoid a warning on start up that says `Fixing permissions
on directory ...`. This can be disabled by setting the value of
environment variable `SET_PERMISSIONS` to `false`.

### Persisting the data directory

TOR runs as the unprivileged `tor` user (uid `100`, gid `101`) and
requires its data directory (`/var/lib/tor` by default) to be owned by the user
running it. Making the directory world-writable is not enough.

The simplest way to persist the data directory is to use a named
volume. Docker initializes a new named volume with the ownership of
the directory in the image so it works out of the box:

```bash
docker run --rm -p 127.0.0.1:9050:9050 -e SOCKS_HOSTNAME=0.0.0.0 -v tor-data:/var/lib/tor leplusorg/tor
```

If you use a bind mount instead (as most NAS templates do), the host
directory is typically owned by `root` and the container cannot take
ownership of it. TOR will then refuse to start with an error like
`/var/lib/tor is not owned by this user`. In that case, either change
the owner of the host directory to the uid and gid of the `tor` user
of the image:

```bash
sudo chown 100:101 /path/on/host
```

or run the container as the owner of the host directory using the
`--user` option of Docker:

```bash
docker run --rm -p 127.0.0.1:9050:9050 -e SOCKS_HOSTNAME=0.0.0.0 -v /path/on/host:/var/lib/tor --user "$(stat -c '%u:%g' /path/on/host)" leplusorg/tor
```

### Debugging

For troubleshooting, you can enable verbose logging by setting the
value of environment variable `DEBUG` to `true`.

## Software Bill of Materials (SBOM)

To get the SBOM for the latest image (in SPDX JSON format), use the
following command:

```bash
docker buildx imagetools inspect leplusorg/tor --format '{{ json (index .SBOM "linux/amd64").SPDX }}'
```

Replace `linux/amd64` by the desired platform (`linux/amd64`, `linux/arm64` etc.).

The release notes include a "Security Fixes" section listing the
vulnerabilities the release fixes: the ones that
[OSV-Scanner](https://google.github.io/osv-scanner/) reports in the image of
the previous release but no longer in the new one. Both images are compared
through these SBOMs, scanned together against the same vulnerability
database.

## Provenance

To get the provenance for the latest image (in JSON format), use the
following command:

```bash
docker buildx imagetools inspect leplusorg/tor --format '{{ json .Provenance }}'
```

## Sigstore

[Sigstore](https://docs.sigstore.dev) is trying to improve supply
chain security by allowing you to verify the origin of an
artifact. You can verify that the image that you use was actually
produced by this repository. This means that if you verify the
signature of the Docker image, you can trust the integrity of the
whole supply chain from code source, to CI/CD build, to distribution
on Maven Central or wherever you got the image from.

You can use the following command to verify the latest image using its
sigstore signature attestation:

```bash
cosign verify leplusorg/tor --certificate-identity-regexp 'https://github\.com/leplusorg/docker-tor/\.github/workflows/.+' --certificate-oidc-issuer 'https://token.actions.githubusercontent.com'
```

The output should look something like this:

```text
Verification for index.docker.io/leplusorg/tor:latest --
The following checks were performed on each of these signatures:
  - The cosign claims were validated
  - Existence of the claims in the transparency log was verified offline
  - The code-signing certificate was verified using trusted certificate authority certificates

[{"critical":...
```

For instructions on how to install `cosign`, please read this [documentation](https://docs.sigstore.dev/cosign/system_config/installation/).

## Request configuration change

Please use [this link](https://github.com/leplusorg/docker-tor/issues/new?assignees=thomasleplus&labels=enhancement&template=feature_request.md&title=%5BFEAT%5D) (GitHub account required) to suggest a change in this image configuration or to expose a new TOR configuration option.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## Security

Please read [SECURITY.md](SECURITY.md) for details on our security policy and how to report security vulnerabilities.

## Code of Conduct

Please read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for details on our code of conduct.

## License

This project is licensed under the terms of the [LICENSE](LICENSE) file.
