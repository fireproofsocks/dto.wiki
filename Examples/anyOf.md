# anyOf

The "anyOf" keyword allows will consider a value valid so long as it validates against any of the list of schemas 
provided.  "anyOf" is less strict than the [oneOf] keyword: "anyOf" validation will pass if the value validates any 
of the defined schemas -- if it validates against all of the defined schemas, that's Ok for "anyOf".