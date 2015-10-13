We use [Grunt](http://gruntjs.com/) for minimising source files and running the demo. To get started, run:

```bash
git clone https://github.com/KWARC/KAT
cd KAT
npm install -g grunt-cli # Might require sudo depending on your system configuration
# Whenever you update you will have to re-run this command.
rm -rf node_modules
# The order is VERY important.
npm install grunt-jsdoc-ng
npm install jsdoc
npm install .
# run either one of the commands below
grunt run # To just start a server
grunt serve # To develop with autoreload enabled.
```

You can then navigate to localhost:3000 and take a look at the demo.
