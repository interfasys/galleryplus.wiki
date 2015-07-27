## Translations

### Concatenated string cannot be processed by the l10n tools

#### Wrong

```
t('gallery',"This is my very long" +
" string, that I want to split");
```

#### Correct

```
t('gallery',"This is my very long string, that I want to split");
```
