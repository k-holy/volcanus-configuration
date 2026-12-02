# Volcanus_Configuration

[![Latest Stable Version](https://poser.pugx.org/volcanus/configuration/v/stable.png)](https://packagist.org/packages/volcanus/configuration)
[![Continuous Integration](https://github.com/k-holy/volcanus-configuration/actions/workflows/ci.yml/badge.svg)](https://github.com/k-holy/volcanus-configuration/actions/workflows/ci.yml)

設定値を保持するための配列風クラスを提供するPHPクラスライブラリです。
定義済みの項目だけを配列アクセス・プロパティアクセスで読み書きでき、配列やTraversableの値は再帰的にラップされます。

## 使い方

以下は [tests/web/index.php](tests/web/index.php) の内容です（PHPの組み込みサーバー等で実行すると動作を確認できます）。

```php
<?php
use Volcanus\Configuration\Configuration;

/**
 * 結果が偽の場合に失敗箇所を表示する
 * (assert_options() は PHP 8.3 で非推奨、assert() は zend.assertions の設定に依存するため使用しない)
 */
function check(bool $result): void
{
    if (!$result) {
        $caller = debug_backtrace(DEBUG_BACKTRACE_IGNORE_ARGS, 1)[0];
        echo '<pre>' . htmlspecialchars(sprintf("Assertion Failed: at %s[%d]\n", $caller['file'], $caller['line'])) . '</pre>';
    }
}


$config = new Configuration();

echo '<p>define()メソッドで項目を定義</p>';
$config->define('foo');
check($config->foo === null);

try {
    $config->bar = true;
} catch (\InvalidArgumentException $e) {
    echo '<p>定義されていない項目へのアクセスは InvalidArgumentException</p>';
}


echo '<p>define()メソッドでは項目の初期値も定義できる</p>';
$config->define('bar', true);
check($config->bar);


echo '<p>定義された項目は値を変更できる</p>';
$config->bar = false;
check($config->bar === false);


try {
    $config->define('bar', false);
} catch (\InvalidArgumentException $e) {
    echo '<p>同名の項目は再定義できない</p>';
}


echo '<p>コンストラクタで定義できる</p>';
$config = new Configuration([
    'foo' => null,
    'bar' => true,
]);
check($config->foo === null);


echo '<p>プロパティアクセス、配列アクセスのどちらも実装済み</p>';
$config = new Configuration([
    'foo' => false,
    'bar' => true,
]);
$config['foo'] = true;
$config->bar = false;
check($config['foo'] === $config->foo);
check($config['bar'] === $config->bar);


echo '<p>クロージャを値にして設定値を動的に※オプション</p>';
$config = new Configuration([
    'foo' => 0,
    'bar' => function ($config) {
        return $config['foo'] * 2;
    },
], Configuration::EXECUTE_CALLABLE);
check($config['bar'] === 0);
$config['foo'] = 1;
check($config['bar'] === 2);
$config['foo'] = 5;
check($config['bar'] === 10);


echo '<p>Countable,Traversableも実装済み</p>';
$config = new Configuration([
    'foo' => false,
    'bar' => true,
]);
check(count($config) === 2);

foreach ($config as $name => $value) {
    switch ($name) {
        case 'foo':
            check($value === false);
            break;
        case 'bar':
            check($value === true);
            break;
    }
}

echo '<p>再帰的に配列アクセス・プロパティアクセス</p>';
$config = new Configuration([
    'array' => ['a' => 'A', 'b' => 'B', 'c' => 'C'],
    'object' => new \ArrayObject([
        'a' => new \ArrayObject([
            'a' => ['a' => 'A', 'b' => 'B', 'c' => ['a' => 'A', 'b' => 'B', 'c' => 'C']],
        ]),
    ]),
]);

check('A' === $config['array']['a']);
check('B' === $config['array']['b']);
check('C' === $config['array']['c']);
check('A' === $config['object']['a']['a']['a']);
check('B' === $config['object']['a']['a']['b']);
check('A' === $config['object']['a']['a']['c']['a']);
check('B' === $config['object']['a']['a']['c']['b']);
check('C' === $config['object']['a']['a']['c']['c']);
check('A' === $config->array->a);
check('B' === $config->array->b);
check('C' === $config->array->c);
check('A' === $config->object->a->a->a);
check('B' === $config->object->a->a->b);
check('A' === $config->object->a->a->c->a);
check('B' === $config->object->a->a->c->b);
check('C' === $config->object->a->a->c->c);

echo '<p>実体はオブジェクトなので、純粋な配列への変換はtoArray()メソッドで</p>';
$array = $config->toArray();
check('A' === $config['array']['a']);
check('B' === $config['array']['b']);
check('C' === $config['array']['c']);
check('A' === $config['object']['a']['a']['a']);
check('B' === $config['object']['a']['a']['b']);
check('A' === $config['object']['a']['a']['c']['a']);
check('B' === $config['object']['a']['a']['c']['b']);
check('C' === $config['object']['a']['a']['c']['c']);
check(is_array($array));
check(is_array($array['array']));
check(is_array($array['object']));
check(is_array($array['object']['a']));

echo '<p>JSON文字列から生成</p>';
$config = Configuration::createFromJson(<<<'JSON'
{
    "foo": true,
    "bar": false,
    "arr": ["A", "B", "C"],
    "dict": {
        "a": "A",
        "b": "B",
        "c": "C"
    }
}
JSON
);
check($config['foo'] === true);
check($config['bar'] === false);
check('A' === $config['arr'][0]);
check('B' === $config['arr'][1]);
check('C' === $config['arr'][2]);
check('A' === $config['dict']['a']);
check('B' === $config['dict']['b']);
check('C' === $config['dict']['c']);

echo '<p>JSON文字列が不正な場合、またはオブジェクト・配列以外の場合は InvalidArgumentException</p>';
foreach (['{', 'null', '"foo"'] as $json) {
    try {
        Configuration::createFromJson($json);
        check(false);
    } catch (\InvalidArgumentException $e) {
        check(true);
    }
}

echo '<p>配列アクセスのキーは文字列または整数のみ、それ以外のキーへの isset() は false</p>';
$config = new Configuration(['A', 'B']);
check('B' === $config[1]);
check(false === isset($config[null]));
try {
    $config[] = 'C';
    check(false);
} catch (\InvalidArgumentException $e) {
    check(true);
}
```

## 対応環境

* PHP 8.3以降（8.3 / 8.4 / 8.5 で動作確認）
