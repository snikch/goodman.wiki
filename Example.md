The following is a sample Go web service that is tested with Dredd and goodman to help you understand how goodman can be used to help bootstrap your application.  Specifically, it will be used to show how you can use dredd hooks to seed a database before API endpoints are tested that require data.  This example will be using a sqlite database.

##Running the example
1. Install the command if you haven't already, instructions can be found [here](https://github.com/snikch/goodman/wiki/Installtion)

2. Move to example directory
```bash
cd $GOPATH/src/github.com/snikch/goodman/example
```

3. Install dredd through package.json provided in /example directory
`npm install`

5. Run dredd with the provided [Makefile]()
`make dredd`

- The `dredd` target