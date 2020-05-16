# 仕様
## ver 0.1
- 1行に1ケース
- 場合分けは第1引数に限る
- 値は自然数に限る
  - 四則演算を組み込みサポートできるけど、とりあえずはなしで
- 対のサポートはのちのち
```haskell
add 0 y = y
add (S x) y = S (add x y)
pred 0 = 0
pred (S x) = x
sub' 0 y = y
sub' (S x) y = pred (sub' x y)
sub x y = sub' y x
if 0 y z = z
if (S x) y z = y
mod' 0 y = 0
mod' (S x) y = if (sub y (mod' x y)) (S (mod' x y)) 0
mod x y = mod' x (pred y)
-- 対のサポート
modseq' 0 y = ()
modseq' (S x) y = (mod y (S (S x))) . (modseq' x y)
modseq x y = modseq' (pred (pred x)) y
forall () = 1
forall (x . y) = if x (forall y) 0
isprime n = forall (modseq n n)
```

### トークンの種類
- `ID`: 識別子 `[a-zA-Z][a-zA-Z0-9_']*`
- `EQ`: 等号 `=`
- `LPAR`: 左かっこ `(`
- `RPAR`: 右かっこ `)`
- `S`: 後者関数 `S`
- `Z`: ゼロ `0`