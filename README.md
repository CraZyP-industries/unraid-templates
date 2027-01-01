# CraZyP Unraid templates

Unraid Community Applications templates from CraZyP Industries.

## ResFork

[ResFork](https://github.com/CraZyP-industries/resfork) manages classic Mac OS files, resource forks, and Type/Creator codes.

- `templates/resfork.xml` is the default app. It starts read-only, requires an access token, and does not unpack files automatically.
- `docs/manual-writable-resfork.xml` is an optional manual-install variant for changing files. Stop the read-only container before starting it on the same port.

The container runs as user and group 99:100. The shared folder must already exist, and that user and group need access to it. To use another user and group, edit `--user=99:100` in Extra Parameters.

See the [ResFork install guide](https://github.com/CraZyP-industries/resfork/blob/v0.9.0/docs/install.md) for details. Report problems in [ResFork issues](https://github.com/CraZyP-industries/resfork/issues).

## License

MIT. See [LICENSE](LICENSE).
