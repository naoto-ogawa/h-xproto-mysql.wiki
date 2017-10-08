

#### 2017-10-08 (Sun)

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

