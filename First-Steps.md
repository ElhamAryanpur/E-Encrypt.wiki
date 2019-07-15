The first steps to start using this tool is:

1. import the library (DUH!)

`import encryptor`

2. then add the class to a variable

`my_encryptor = encryptor.Encryptor()`

3. Create a salt because almost everything you will do with this tool will need a salt!

`my_salt = my_encryptor.encrypt_salt(<Salt>)`

That is all for the first steps! Let's get to the **fun** parts!