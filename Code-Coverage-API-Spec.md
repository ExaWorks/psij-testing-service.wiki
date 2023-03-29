To retrieve files:
1) Get Commit: from here:
<img width="892" alt="Screen Shot 2023-03-17 at 11 17 50 AM" src="https://user-images.githubusercontent.com/59938691/225986491-6a25cd09-f229-4d89-af7b-ae703f208ff4.png">



2) Then make requests like this:
 https://raw.githubusercontent.com/ExaWorks/psij-python/d3363c04175bc1644db2ee48698e3597adc231d2/Makefile
That will give you the file as it was at that commit


***

To get actual coverage info:
git clone git@github.com:ExaWorks/psij-python.git

* cd psij-python/
* pip install -r requirements-tests.txt
* make coverage-tests

that makes coverage.xml



# Sample API for FE to BE.

<img width="516" alt="Screen Shot 2023-03-29 at 11 14 02 AM" src="https://user-images.githubusercontent.com/59938691/228631033-fef3b1d8-ab12-4ca4-ab35-6aba3dce8185.png">


{
  "tree": {
    "open": true,
    "contents": [
      {
        "folder": {
          "open": true,
          "contents": []
        }
      }
    ]
  },
  "rightSide": [
    {
      "code": " This allows running things like make tests ---k local\" to pass \"-k local\" as args to pytest in the test target",
      "status": "white"
    },
    {
      "code": "ifeq (tests, $(firstword $(MAKECMDGOALS)))  TESTARGS := $(wordlist 2, $(words $(MAKECMDGOALS)), $(MAKECMDGOALS)) $(eval $(TESTARGS):;@true) endif",
      "status": "green"
    }
  ]
}






