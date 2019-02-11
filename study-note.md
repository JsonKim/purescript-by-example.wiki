### 6.10 Nullary Type Classes
unsafePartial에 대해서 더 볼 것

### 7.4 Lifting Arbitrary Functions
```purescript
-- Maybe에 대해서
-- address <$>
> :t map address
Maybe String -> Maybe (String -> String -> Address)

-- address <$> Just "123"
> :t map address (Just "123")
Maybe (String -> String -> Address)

-- address <$> Just "123" <*>
> :t apply (map address (Just "123"))
Maybe String -> Maybe (String -> Address)
```