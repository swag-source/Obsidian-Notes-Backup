## Signing vs Encrypting
In order to understand the difference between signing and encrypting, we must understand the contextual difference between these two.
* **Encrypting:** Process in which a message is sent between parts where only one part wants to be able to read a message. The idea is that:
	* **User A:** Generates a message $M$ and encrypt it with $q$ (**User B** public key).
	* **User B:** Recieves the message encrypted by **User A** and decrypts it with his private key $p$.
* **Signing:** Provide a proof that a person actually manipulated/generated/commited to a document. The user signs with his private key (which is impossible to vulnerate) for people to use his public key to decrypt the content.
	* **User B:** Signs a document with his private key and shares it with other parties to verify he was responsible of that document. Publicly shares his public key.
	* **User A:** Can access **User B**'s public key and verify that he can verify the signature with his public key $\implies$ **User B** actually signed the document.

*Example*
We want to achieve the following:
1. *Generate a message*
2. *Encrypt it with a public key*
3. *Decrypt it with a private key*

Generate *(public key, private key)* pair.
```bash
cd ~/.ssh
openssl pubkutl
```


