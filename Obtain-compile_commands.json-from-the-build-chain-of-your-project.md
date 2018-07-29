# _JSON compilation database_ creation

## via [Build EAR](https://github.com/rizsotto/Bear)

  ```bash
  $ make clean
  $ bear make -j6
  ```

## via cmake

  ```bash
  $ cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=1 /path/to/src
  ```

# _JSON compilation database_ result

  ```bash
  $ ls -la
  [..]
  -rw-r--r--   1 till  staff  3519617 Oct 10 22:07 compile_commands.json
  [..]
  ```