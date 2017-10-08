

#### 2017-10-08 (Sun)

##### Proxy ScreenShot

Now proxy working! 🎉 

![Proxy](https://github.com/naoto-ogawa/h-xproto-mysql/wiki/images/proxy.png)

Need to refactor code.

##### Basic Pitfall

I've fallen into an error as follows:
```haskell
*** Exception: src/PPrint01.hs:(89,1)-(98,131): Non-exhaustive patterns in function myFunc
```
Haskell is a strongly typed language, so I never thought I got such an error. I was wondering hours. The reason is very simple. I just forgot handling empty list.

```haskell
buzz :: [Char] -> Bool
buzz (x:xs) = x == 'a'

 > buzz "ab"
True
 > buzz "xb"
False
 > buzz ""
*** Exception: src/PPrint01.hs:113:1-22: Non-exhaustive patterns in function buzz
```
Need to add.
```haskell
buzz [] = False
```
I am still a beginner. 😢 


##### Message Record Formatting

I'm working on a proxy facility for the library and trying to implement logging for messages. I use [Text.Pretty.Simple](https://hackage.haskell.org/package/pretty-simple-2.0.0.0/docs/Text-Pretty-Simple.html) package, which is fine. But the output of a message is a little bit noisy, because Nothing fields are displayed. For example  
```haskell
Right
    ( PCS
        ( CapabilitiesSet
            { capabilities = Capabilities
                { capabilities = fromList
                    [ Capability
                        { name = "client.pwd_expire_ok"
                        , value = Any
                            { type' = SCALAR
                            , scalar = Just
                                ( Scalar
                                    { type' = V_BOOL
                                    , v_signed_int = Nothing    -- (*)
                                    , v_unsigned_int = Nothing    -- (*)
                                    , v_octets = Nothing    -- (*)
                                    , v_double = Nothing    -- (*)
                                    , v_float = Nothing    -- (*)
                                    , v_bool = Just True    -- (##)
                                    , v_string = Nothing    -- (*)
                                    }
                                )
                            , obj = Nothing
                            , array = Nothing
                            }
                        }
                    ]
                }
            }
        )
    )
```
You notice the Scalar record above has only a boolean value (##), but other values (*) are printed. So I am trying to remove Nothing values.

#### 2017-10-07 (Sat)

Writing client library for a database requires much knowledge, not only MySQL but also other areas. I noticed that I don't know network programing well. So now I am reading [TCP/IP Sockets in C: Practical Guide for Programmers (The Practical Guides) ](https://www.amazon.com/dp/B0028QGNB4/) (Yes I am reading the Japanese translated Version. 😀 ). Though the book published about 15 years ago, it's not outdated. I haven't finished yet, but I think it explains TCP/IP programming short and concise.
