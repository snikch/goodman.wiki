The following is a sample Go web service that is tested with Dredd and goodman to help you understand how goodman can be used to help bootstrap your application.  Specifically, it will be used to show how you can use dredd hooks to seed a database before API endpoints are tested that require data.  This example will be using a sqlite database.

**This example uses [govendor](https://github.com/kardianos/govendor), you must install this prior to running the example**

##Running the example
1. Install the command if you haven't already, instructions can be found [here](https://github.com/snikch/goodman/wiki/Installtion)

2. Move to example directory
```bash
cd $GOPATH/src/github.com/snikch/goodman/example
```

3. Install dredd through package.json provided
```bash
# Make sure cwd is $GOPATH/src/github.com/snikch/goodman/example
npm install
```

4. Install vendor'ed libraries through govendor
```bash
# Make sure cwd is $GOPATH/src/github.com/snikch/goodman/example
$GOPATH/bin/govendor sync
```

5. Run dredd with the provided Makefile
`make dredd`
  - The Makefile is made available to compile both the hooks/hooks.go and main.go files and then run dredd.  This just so it is easily done in one step.