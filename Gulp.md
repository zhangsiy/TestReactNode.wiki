### Useful Modules

* 'del'
  * Delete files and folders, helpful for tasks involving cleanup
* 'child-process-promise'
  * Spin off a command in a child process, and get handle with promise style
  * 'exec': execute the command synchronously within the child process.
  * 'spawn': execute the command asynchronously within the child process.
  * use the `stdio:'inherit'` option to allow child process to directly project console IO onto main process
* 'yargs'
  * allow reading arguments from gulp commands