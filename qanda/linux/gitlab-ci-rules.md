# GITLAB CI/CD Какие существуют способы контроля запуска job в GitLab CI?
- с помощью правил `rules` или/в сочетании `when`
- пример:
```yml
Distribute:
  rules:
  - if: $CI_MERGE_REQUEST_IID
    when: never
  - if: $RELEASE_TAG
    when: manual
  - when: never

```
- when: always | on_success | on_failure | manual | never
