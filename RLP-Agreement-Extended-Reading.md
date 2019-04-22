## RLP Agreement Extended Reading

This article is an extended reading to HPB repository. RLP coding is the main method in serializing data. This article introduces the main rules and principle analysis for RLP coding. RLP coding is more efficient in processing data, especially when uniformly using length and type as prefix. In fact, RLP is a structured extension based on ASCII encoding, which is a very compact structured coding scheme and can represent both the length and types.

RLP (Recursive Length Prefix) is a kind of encoding algorithm used to encode binary data of any embedded structure. It is the main method in serializing/deserializing data in Ethereum. Block, transaction and other data will be encoded by RLP and then stored in the database to maintain persistence.

------

**RLP definition**

The definition of RLP encoding only deals with two types of data: one is character string (such as a byte arrays), and the other is list. Character string refers to a string of binary data while list is a embedded recursive structure that contains strings and lists. For instance, ["cat",["puppy","cow"],"horse",[[] ], "pig", [""], "sheep"] is a complicated list. Other types of data need to be transformed into the above two categories. The transformation rules are not defined by RLP coding and are subject to your own rules. For example, struct can be transformed into list, and int can be transformed into binary (belonging to string).

To know more about RLP, please visit [RLP](https://github.com/ethereum/wiki/wiki/RLP) for furtherreference.



