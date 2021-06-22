
# For developing the app

Run

`dart pub run build_runner watch --delete-conflicting-outputs --use-polling-watcher`

If it does not work execute the following and than the command above again


`dart clean`
`dart pub cache repair`
`dart pub get`
`dart pub run build_runner clean`

and you can start coding.
Don't forget to check the [Coding guidelines](https://github.com/CyBear-Jinni/CBJ_Hub/wiki/Coding-guidelines).