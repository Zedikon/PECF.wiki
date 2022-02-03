Welcome to the PECF wiki!

**PECF DOCS**

**Structure of PECF string:**

the structure of the pecf string consists of the variable name and its value. Let's look at the example below:

hehe:not hehe

**PECF string parsing:**

To parse the PECF string, you need to call the decode function from the main library. This function takes two parameters (the name of the variable that contains the string, the name of the variable whose value should be obtained. See example below.

exampe = "hehe:not hehe"
print(pecf.decode(example, "hehe"))


