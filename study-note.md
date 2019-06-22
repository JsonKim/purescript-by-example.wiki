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

### 8장의 Eff
0.12 부터 Eff가 Effect로 변경 되었다.

8.8 ~ 8.16까지는 [effect의 문서](https://github.com/purescript/purescript-effect)를 참고하자.

[여기](https://qiita.com/hansel_no_kioku/items/0ca22c2213b7d9b2a31e)는 8.17 Mutable State에 참고가 되었다.

[여기의 diff](https://github.com/kRITZCREEK/pscid/pull/44/files)는 코드 변경에 도움을 주었다.
