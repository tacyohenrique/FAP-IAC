# FAP-IAC

[Português](README.md) · **English**

Original Terraform and Docker lab submission. The exercise creates an Ubuntu 22.04 container using the Docker provider.

## Continuing the work

Fixes, tests and examples live in [ALPHATECH-IAC](https://github.com/tacyohenrique/ALPHATECH-IAC). Open new tasks in the [lab issue tracker](https://github.com/tacyohenrique/ALPHATECH-IAC/issues).

The [terraform](terraform/) directory preserves the submitted coursework. Both copies shared the same directory at commit `c363b91`. To compare the submission with the maintained version, run this from the parent directory of both clones:

```bash
diff -ru --exclude=.terraform FAP-IAC/terraform ALPHATECH-IAC/terraform
```

The command shows differences without modifying files. The maintained lockfile may include checksums for additional platforms.

[Public Trello board](https://trello.com/b/GJ2IFcZ9)
