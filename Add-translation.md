## Add Translation in Explorer

1. Create an json file `<language name>.json` inside [i18n folder](https://github.com/nemfoundation/symbol-explorer/tree/master/src/config/i18n).

2. Copy all translation key from here [en-us.json](https://github.com/nemfoundation/symbol-explorer/blob/master/src/config/i18n/en-us.json) into your new created `<language name>.json`

3. Start changing your language in `<language name>.json`.

4. Append `<language name>.json` into this file [Here](https://github.com/nemfoundation/symbol-explorer/blob/cae73e10823416acf7d46f8074c83e6be637c777/src/config/i18n/index.js#L1).

### Example
```text
const languages = {
  'en-us': require('./en-us.json'),
  ...
  'new-language': require('./`<language name>.json')
}
```
