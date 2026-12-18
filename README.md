<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-html-tags">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# js-html-tags

[![CI](https://github.com/hexlet-components/js-html-tags/actions/workflows/nodeci.yml/badge.svg)](https://github.com/hexlet-components/js-html-tags/actions/workflows/nodeci.yml)
[![Check](https://github.com/hexlet-components/js-html-tags/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/js-html-tags/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-html-tags), образовательного проекта.

## Зачем это нужно

Сборка HTML из вложенных массивов: дерево тегов описывается данными, а строка получается из него функцией.

Нужна курсам, где показывают разделение представления и данных, и почему собирать разметку конкатенацией строк плохо кончается.

## Install

```sh
npm install @hexlet/html-tags
```

## Usage example

```javascript
import {
  node, addChild, make, append, toString, hasChildren,
} from '@hexlet/html-tags';

const p = node('p', 'paragraph');
const ul = node('ul');
const ul2 = addChild(ul, node('li', 'body'));
const ul3 = addChild(ul2, node('li', 'another body'));
const dom1 = make();
const dom2 = append(dom1, p);
const dom3 = append(dom2, ul3);

toString(dom3);
// '<p>paragraph</p><ul><li>body</li><li>another body</li></ul>';

getName(p); // 'p'
getValue(p); // 'paragraph'
hasChildren(p); // false
```

For more information, see the [Full Documentation](https://github.com/hexlet-components/js-html-tags/tree/master/docs)
