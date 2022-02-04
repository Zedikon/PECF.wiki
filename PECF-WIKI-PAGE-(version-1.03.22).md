## PECF DOCS

**Structure of PECF string:**

the structure of the pecf string consists of the variable name, its value and tags of the data type of your variable. Let's look at the example below:

hehe:not hehe

**PECF string parsing:**

To parse the PECF string, you need to call the decode function from the main library. This function takes two parameters (the name of the variable that contains the string, the name of the variable whose value should be obtained. See example below.

exampe = "hehe:not hehe str"

print(pecf.decode(example, "hehe"))

// result: not hehe

**Tags:**

you can say PECF what type of data does this variable carry. At the moment, only two tags are available: integer and string. To specify type of your variable PECF, put the label "str" or "int" at the end, which respectively means string or integer. If you do not specify a label, PECF will give your variable the type string by default.

see example using tags below.

example = "five: 5 int"
print(example + 5)

// result: 10


