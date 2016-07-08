# Buttermilk Crypto

Buttermilk Crypto is a project serving an overall ambition to replace PKIX with something more contemporary and viable. We have plenty of interesting cryptographic algorithms these days, but few ways to make use of them.

## Version 1.0.0 release

The specific objectives explored by the project in the version 1.0.0 release were:

  - techniques to measure entropy of binary data (and thus the strength of keys and passwords)
  - work on key vaulting
  - work on contemporary key materials formats
  - work on Handles and unique data structure identification across the data domain
  
Specific to the Java(tm) programming language, work was done to extract Java-based cryptography from the JCE provider framework, which is a superstructure built on top of the PKIX and ASN.1 encodings. 
  
I think version 1.0 was able to demonstrate it is feasible to do practical work in cryptography without PKIX, ASN.1, and in the Java(tm) context, without the JCE. 

## Version 2

Work on version 2.0 will be based on insights I learned while doing the [tweetPepper](https://github.com/buttermilk-crypto/tweetPepper) project, which has a different FOSS licensing arrangement than Buttermilk. 

TweetPepper created an opportunity to try out some alternative approaches to the key materials format; you might say a different set of pathways which I thought about at the time but didn't use - then. 

In Buttermilk 1.0 Key Materials format, the format layout looked like this:

    {
      "Version" : "Buttermilk Key Materials 1.0",
      "RegHandle" : "Chinese Eyes",
      "Email" : "dave@cryptoregistry.com",
      "Contacts" : {
        "53c8f804-28e5-4608-a113-1555f5f902e5" : {
          "GivenName.0" : "David"
     }
    },
    "Data" : {
    "Local" : {
      "4c6b616b-75ac-450b-8d67-1ca27a312158" : {
        "Copyright" : "© 2014, David R. Smith. All Rights Reserved",
        "License" : "http://www.apache.org/licenses/LICENSE-2.0.txt"
      }
     }
    },
    "Keys" : {
    "b7a90f74-1b8d-478e-b169-79ce5611864b-P" : {
      "KeyAlgorithm" : "Curve25519",
      "CreatedOn" : "2016-02-14T11:08:29.277+11:00",
      "Encoding" : "Base64url",
      "P" : "StY0Zs7CQNM7ZXOrZhFCeA5Mg3Dr-7vMkJMGARJOd3Q="
     }
    },
    "Signatures" : {
    "be365871-2c57-4e5c-af3f-31eb8da7e340" : {
      "CreatedOn" : "2015-07-15T04:57:07+0000",
      "SignedWith" : "b7a90f74-1b8d-478e-b169-79ce5611864b",
      "SignedBy" : "Chinese Eyes",
      "SignatureAlgorithm" : "ECKCDSA",
      "DigestAlgorithm" : "SHA-256",
      "v" : "6J2ZyGAPZycPAnJoZz2WV26f4xwHse4xeW9IuUlhngM=",
      "r" : "hozrDftAWimLEp-e7CM_u-qVctCXW1QxX469SyzafLY=",
      "DataRefs" : "be365871-2c57-4e5c-af3f-31eb8da7e340:SignedBy, .SignedWith, b7a90f74-1b8d-478e-b169-79ce5611864b:Handle, .CreatedOn, .KeyAlgorithm, .P, 53c8f804-28e5-4608-a113-1555f5f902e5:GivenName.0, 4c6b616b-75ac-450b-8d67-1ca27a312158:Copyright, .License"
      }
     }
    }
 
The idea was to group key materials data into several different buckets: Contacts, Data, Keys, Signatures, prepended with a header which contained a unifying token called a Registration Handle. This handle would allow for lookups and would tie keys and signatures to individual secret keepers.

One of the basic observations about PKIX, which I made during my analysis of that system, is that it lacks a unifying token to bind the data about a key to the key itself. X.509 certificates are supposed to do this, but do not succeed very well, as they depend on the X.500 approach to represent the data. That might have been good enough in 1980, but with Big Data we need a better approach. 

TweetPepper introduced the concept of Blocks. Blocks are a simplification on the structure which reduces down to a header and a "Contents" object containing JSON-encoded objects. It's a flattened structure. Here is an example for a New Hope key (greatly truncated, obviously. The full key can be seen [here](https://github.com/buttermilk-crypto/tweetPepper/blob/master/src/test/resources/alice-newhope-keys.json)):

    {
      "Version": "TweetPepper® Keystore Format 1.0",
      "Contents": {
        "6B5xliu1yE7T1fyIM9aBwl-X": {
          "KeyAlgorithm": "NewHope",
          "KeyUsage": "Agreement",
          "CreatedOn": "2016-06-13T19:14:44.724+10:00",
          "P": [
            "2hyVlLR6L3kf9lPMPT_uqjop21Fh1JasFqdcOl4deHYUTah0AYfZFMInwp8sBjHheFpJ-XJr",
           ...
          ],
          "X": [
            "dHBAAABAAAFLlWjDAtSW8aujb5BRsBo5oh0NQ9bHEF08CLWjp1NkjPDcdOOhXLlPLsZ4z93t",
           ...
          ]
        }
      }
    } 
 
There is only one Block in the "Contents" section in this example, which is the encrypted New Hope key. It is identified by a 128 bit unique value encoded into a 22 byte block, with a 2 byte type indicator (-X). X implies the contents of the block is a key which has both the public portion and the secret part in a protected format. 

In Buttermilk 1.0 I used UUIDs, which are 36 byte structures, as the identifiers; but I found it is possible to more tightly pack the UUID contents into the 22 byte format by using bijection. I think the result is cleaner. 

Have a look at a more complete example from TweetPepper:

	{
	  "Version": "Buttermilk Tweet Pepper 1.0",
	  "KMUHandle": "5fAC3UdTDgbFA1sZ65R0pH-T",
	  "AdminEmail": "dave@cryptoregistry.com",
	  "Contents": {
	    "3NB3h7MksqYPtFdZP3CPb1-C": {
	      "ContactType": "Person",
	      "GivenName.0": "David",
	      "FamilyName.0": "Smith",
	      "Email.0": "dave@cryptoregistry.com",
	      "MobilePhone.0": "+61449957431",
	      "TwitterHandle": "Chinese_Knees",
	      "Country": "AU"
	    },
	    "3fupgTUJQldeYTceMErS90-D": {
	      "Copyright": "Copyright 2016 by David R. Smith. All Rights Reserved",
	      "TermsOfServiceAgreement": "I agree to cryptoregistry.com's Terms of Service",
	      "InfoAffirmation": [
		"I affirm the information I have entered in this file is valid and correct."
	      ]
	    },
	    "3yW9H8jgN5yN5DoF4pCEFt-P": {
	      "KeyAlgorithm": "TweetNaCl",
	      "KeyUsage": "Boxing",
	      "CreatedOn": "2016-05-22T09:13:17.894+10:00",
	      "P": "nH26f2KYi-HXg3cJB6DhcjiPTY37U4hFLcNkbAGCvUg="
	    },
	    "2f18cpRAuoL5BKR0swGXaJ-P": {
	      "KeyAlgorithm": "TweetNaCl",
	      "KeyUsage": "Signing",
	      "CreatedOn": "2016-05-22T09:13:17.932+10:00",
	      "P": "ST04RKE8S8gVXwIz2MljBofEL_dDObHUD1ZgZWrTLUc="
	    },
	    "2hWJbTc8sdI0oEQNBk6j30-S": {
	      "CreatedOn": "2016-05-22T09:30:47.802+10:00",
	      "DigestAlgorithm": "CubeHash-256",
	      "SignedWith": "2f18cpRAuoL5BKR0swGXaJ",
	      "SignedBy": "Chinese_Knees",
	      "s": [
		"Gr2twpavHWI2UbqH8rnCawUL8gt8ZpZqSpjbOsJ7JGaRmJLBMPOlkdFalzqdnBRuWGSbKsdw",
		"FAFNmhwvGHTwBVMqL0tZm9oxSVRlPNMNW5zifmRFcmvISr-W6KlqOQ0B"
	      ],
	      "DataRefs": [
		"2hWJbTc8sdI0oEQNBk6j30-S:CreatedOn",
		".SignedBy",
		".SignedWith",
		"3NB3h7MksqYPtFdZP3CPb1-C:ContactType",
		".GivenName.0",
		".FamilyName.0",
		".Email.0",
		".MobilePhone.0",
		".TwitterHandle",
		".Country",
		"3fupgTUJQldeYTceMErS90-D:Copyright",
		".TermsOfServiceAgreement",
		".InfoAffirmation",
		"3yW9H8jgN5yN5DoF4pCEFt-P:KeyAlgorithm",
		".KeyUsage",
		".CreatedOn",
		".P",
		"2f18cpRAuoL5BKR0swGXaJ-P:KeyAlgorithm",
		".KeyUsage",
		".CreatedOn",
		".P"
	      ]
	    }
	  }
	}

If you do a comparison with the earlier Buttermilk example above you'll see many of the same type of contents - Contacts, Data, Keys, and digital signatures - but they are organized into Blocks, and there is a KMUHandle instead of a Registration Handle. The KMU or "Key Materials Unit" Handle is essentially a transaction ID. The Registration Handle has disappeared for the moment because I wanted to focus on the Blocks concept. 

Here are some of the ideas which were demonstrated in TweetPepper:

  - Contemporary algorithms need contemporary, lightweight, flexible, PKI
  - Blocks (simple JSON objects with unique identifiers) are sufficient structurally for this purpose
  - Blocks are well-suited for storage in Big Data systems and for messaging, etc.
  - 36 byte UUIDs can be compressed into 22 byte identifiers and retain 128 bits of uniqueness
  - More complex cryptographic structures such as key encapsulation can be built up from simpler structures if the available set of algorithms is sufficient; sometimes a new algorithm needs to be added to complete the picture
  - Keystores can be more secure and use contemporary algorithms such as SCrypt.
  - Keystores can be wrapped in an image format such as PNG and thus take a visual representation.  

I would like to integrate these ideas into buttermilk, and this will comprise the work for version 2.0.



