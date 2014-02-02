## Usage
```js
var onecrypt = require('onecrypt');
var key = onecrypt.gen_key();
var mackey = onecrypt.gen_key();
```
Notes:
* There is no asynchronous way to call this method.  It's intended to be used on an infrequent basis, potentially manually on the command line.
* It produces an appropriate key for the `onecrypt` encipher/decipher methods, which uses aes256.
* For use with the `onecrypt` encipher/decipher methods, generating a second key for producing an HMAC is **strongly** recommended.

### How'sit work?
Those of us not immersed in security and cryptography think of a **key** sort of like a **password**.  That's true in the sense that it's a secret that, when you enter it, provides you access to restricted content.  With passwords we try to find some compromise between something we think will be hard for someone else to figure out and easy for us to remember(*), and perhaps we assume that we should use the same approach to create a cryptographic key that we use to encrypt secret data.  However, cryptographic keys are a somewhat different beast with certain restrictions on how they can be constructed and certain characteristics that they must have.

***
(*) - Using passwords we can remember is becoming more and more foolhardy.  See [Password Encryption](https://github.com/jmshinn/onecrypt/wiki/Password-Encryption) for more info.
***

Keys, as used in cryptography, aren't secrets that we use to unlock a door to a secret place like passwords are.  Cryptographic keys are more like a disguise we use to transform things we want hidden so that we can hide them in plain sight.  If that sounds like a much more tenuous concept than a lock on a door, that's because it is.  But we're in luck.  Cryptographers have developed ways to use these disguises in such a way that, as long as you **_create_** and **_apply_** them correctly, it's *impossible* to figure out what's hiding under that disguise.  But be wary.  If you don't create the key in the right way, then that's one way you can open up ways to see through the disguise.  [_Womp womp_](http://www.urbandictionary.com/define.php?term=Womp+Womp).

A common concept in security is that in order to successfully secure something, you need to do everything 100% correctly; an attacker only needs to find one hole to get through.

With that in mind, we've used the following parameters to generate keys with the default options:
* We're using aes256, so generate 256-bit keys.  This is pretty much a no-brainer, the key length is what determines which version of AES you're using.  If you'd like to use this tool to generate keys for aes128, then you can either lop off half the bits (a [technique in use at 1Password - see "2. Tougher key derivation"](http://blog.agilebits.com/2013/03/09/guess-why-were-moving-to-256-bit-aes-keys/), and fairly safe given the next point) or request fewer, though since you can't perform 128-bit encryption with onecrypt it's perhaps a dubious choice.
* We're using a [CSPRNG](http://en.wikipedia.org/wiki/Cryptographically_secure_pseudorandom_number_generator) [built into node's crypto library](http://nodejs.org/api/crypto.html#crypto_crypto_randombytes_size_callback) to generate random bytes suitable for cryptographic purposes.

The end result of default key generation is virtually identical to this:
```js
var key = require('crypto').randomBytes(32).toString('base64');
```
... a couple things to note, just in case this is the first time you've worked with code like this: a) 32 _bytes_ = 256 _bits_, and b) I `base64` encode the result with the intention to make storing the key as straight forward as possible, rather than returning a node Buffer.

A few options you can pass in, and what they do:
```js
var params = {
    // byte_length, bit_length are used to adjust the output key length. choose how you'd like to count
    // you could use this to generate a double length key and split it for key & mackey
    byte_length: 32, // default - null
    bit_length: 256, // default - null - ignored if byte_length is set

    // requesting raw output will return a node Buffer object instead of an encoded string
    raw: true, // default - false

    // wraps the call in a try/catch to prevent throwing errors, you'll have to check for null return
    safe: true, // default - false

    // if you'd like to generate a key from a password that you provide, then you'll need the following options
    // details are below
    password: 'this is my password', // default: null
    // salt should be randomly generated, if this is the first time you're creating your key then leave this blank
    salt: 'this should be random', // default: null
    iterations: 262144, // default: 262144
    // if you want to generate this same key from this password again and are letting the system determine salt and
    // iterations, then pass those values back so we can store and use them again
    return_params: true // default: false
}
```