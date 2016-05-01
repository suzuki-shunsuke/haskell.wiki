プロジェクト名: wai-app

```
$ stack new wai-app
```

```
Setup.hs
app/
  Main.hs
src/
  Lib.hs
test/
  Spec.hs
stack.yaml
wai-app.cabal
```

* wai-app.cabalに依存関係(wai, warp, http-types)を追加
* app/Main.hsを編集

```
$ stack build
$ stack exec wai-app-exe
```
