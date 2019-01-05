# Error Popup

## Not indexed

Make sure the source file is indexed and the location in question is being compiled in the given setup.

- Double check that the source file is being included within the project's compile_commands.json.
- [Make sure rdm is using the latest version of compile_commands.json](https://github.com/tillt/RTagsComplete/wiki/Supply-rdm-with-compile_commands.json).

## Failed to connect to RTags server

- [Install RTags](https://github.com/tillt/RTagsComplete/wiki/Install-RTags).
- [Make sure rdm is active](https://github.com/tillt/RTagsComplete/wiki/Make-sure-rdm-is-active).

## RTags command failed with status 1

Commonly happens when reaching parts of a source-file that is not part of the compilation unit (eg. stripped away by the preprocessor). There may however be a lot of other reasons for this failure.


# Troubleshooting

## Enable verbose logging within Sublime's console

```
  // Enable enhanced, rather verbose logging for troubleshooting.
  "verbose_log": true,
```

## Check the rdm log-output in a shell

```bash
tail -f /usr/local/var/log/rtags.log
```