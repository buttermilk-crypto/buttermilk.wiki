# Buttermilk Crypto

Buttermilk Crypto is a project serving an overall ambition to replace PKIX with something more contemporary and viable. We have plenty of interesting cryptographic algorithms these days, but few ways to make use of them.

## Version 1.0.0 release

The specific objectives explored by the project in the version 1.0.0 release were:

  - techniques to measure entropy of binary data (and thus the strength of keys and passwords)
  - work on key vaulting
  - work on contemporary key materials formats
  
Specific to the Java(tm) programming language, work was done to extract Java-based cryptography from the JCE provider framework, which is a superstructure built on top of the PKIX and ASN.1 encodings. 
  
I think version 1.0 was able to demonstrate it is feasible to do practical work in cryptography without PKIX, ASN.1, and in the Java(tm) context, without the JCE.  

## Version 2

Work on version 2.0 will be based on insights I learned while doing the [tweetPepper](https://github.com/buttermilk-crypto/tweetPepper) project. 

TweetPepper gave me an opportunity to try out some alternative approaches in the key materials format. 

In Buttermilk 1.0 Key Materials format, the layout looked like this:

 

 


