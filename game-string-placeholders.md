# Placeholder checklist for game and app translations

Run this on every translated string file before a build.

- [ ] Every `{0}`, `{name}`, `{{var}}` and `${var}` in the source is in the translation
- [ ] Variable names inside braces were not translated
- [ ] printf codes (`%s`, `%d`, `%1$s`, `%@`) match in type and count
- [ ] If word order changed, numbered forms (`%1$s`, `%2$s`) are used
- [ ] Rich text tags such as `<color>` open and close in the right order
- [ ] BBCode-style tags such as `[color]` are intact
- [ ] `\n` escapes survived
- [ ] `$VARIABLES`, `:icon:` codes and HTML entities are unchanged
- [ ] No string has a placeholder the source does not have

Example:

    source:      You found {count} <b>coins</b>!
    broken:      <b>{개수}</b>개의 코인을 찾았어요!
    fixed:       <b>코인</b> {count}개를 찾았어요!

A free browser checker for the same list (key=value, JSON or plain lines):

<https://manitools.pages.dev/tools/game-string-placeholder-checker/?utm_source=github>
