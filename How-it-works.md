# Exclusive or

Encryption processor based on **Exclusive or (XOR)**. Is a logical operation that is true if and only if its arguments differ.

### XOR truth table
```
| Input | Output    10110110
| A | B |_______    XOR
| 0 | 0 |   0   |   01111010
| 0 | 1 |   1   |   =
| 1 | 0 |   1   |   11001010
| 1 | 1 |   0   |
```

When encrypting file, you can use a passphrase as a key, and the XOR operation of the corresponding key character (byte) is applied to each i-th byte of the file (**file length** mod **i**).

# Actions

Actions are an additional way of protecting a file. Arithmetic or logical actions, defined by a special file, are applied on each byte of the file. Actions provide more options to protect a file.

An action file can be created manually in a program OR any other file can be used as such, the program itself will determine the appropriate byte pair sequence to create each action. If no action is found in the file, the program will stop.

The actions are applied on each byte.

### Available actions

- Plus (+)
- Inverse (~)
- XOR (^)
- Left cyclic shift (<)
- Right cyclic shift  (>)