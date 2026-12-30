# wang-config

Deterministic flat backend configuration in Wang. Merge layers without mutating inputs; validate typed values without leaking them into errors. No dependencies or automatic environment enumeration.

## Example / 示例

```wang
import "../src/Lib.wang" as Config;

fn main() {
    var defaults = Config.NewLayer();
    defaults.Set("Port", "8080");
    var parsed = Config.FromJson(Json.Parse(r#"{"Port":8081,"Enabled":true}"#));
    Assert(parsed.Ok);
    var snapshot = Config.NewLayer();
    snapshot.Set("APP_Port", "9000");
    var selected = Config.SelectEnvironment(snapshot, "APP_", ["Port"]);
    Assert(selected.Ok);
    var settings = Config.Merge(defaults, parsed.Values, selected.Values, Config.NewLayer());
    var port = Config.ReadInt32(settings, "Port");
    Assert(port.Ok);
    AssertEq(port.Value, 9000);
}
```

The example runs from `examples/Main.wang`; consumers may instead use their dependency manifest alias. The file layer accepts already parsed JSON or flat YAML objects via the built-in `Json`/`yamlconfig` parsers; existing TOML parser output can be supplied as a string map. Parsing/I/O remains the caller's responsibility. No silent defaults on invalid data; distinguish missing from empty strings. Select only declared environment names from a caller-supplied snapshot; the library itself does not read process environment, log values, or discover secrets.

## API / 接口

| API | English | 中文 |
| --- | --- | --- |
| `NewLayer()` | Empty string map | 空字符串映射 |
| `Merge(defaults, file, environment, overrides)` | Return a new map, last layer wins | 新映射，后层覆盖前层 |
| `FromJson(document)` | Convert flat scalar object atomically; only ASCII alphanumeric/underscore keys (1–128), int/bool/string values | 原子转换平面对象，仅接受长度 1–128 的 ASCII 字母数字下划线键与整数、布尔、字符串值 |
| `SelectEnvironment(snapshot, prefix, keys)` | Select allowlisted exact keys from supplied snapshot; preserve missing vs empty | 从传入快照按前缀与白名单选取精确键，区分不存在与空值 |
| `ReadString(layer, key)` | Return exact value or missing error | 返回原文或缺失错误 |
| `ReadInt32(layer, key)` | Strict decimal signed integer, range checked, no plus/leading zeros/whitespace | 严格十进制有符号整数，检查边界，不接受加号、前导零、空格 |
| `ReadBool(layer, key)` | Accept exact `true` or `false` | 仅接受精确 `true` 或 `false` |

Result types expose `Ok`, `Error`, and `Value` (typed readers) or `Values` (layer conversions). Errors contain fixed machine-readable codes only: `missing`, `invalid_int32`, `invalid_bool`, `expected_object`, `invalid_key`, `unsupported_value_type`. Failed conversion returns an empty map. The map itself contains raw values; don't log or expose it. No nested schema, encrypted storage, full YAML/TOML parsing, or host environment loading claim.

返回类型包含 `Ok`、`Error`、`Value`（读取）或 `Values`（层转换）。诊断只含固定错误码，不附值；失败转换不返回部分数据。映射仍含原始配置，禁止直接输出日志。该库不宣称已提供嵌套 schema、加密存储、完整 YAML/TOML 解析或宿主环境自动读取。

## Verify / 验证

```sh
wang test tests/Config.test.wang --strict -j 1
wang test tests/Config.test.wang --strict --native -j 1
```

Validated Wang 1.0.9 (macOS arm64): 5 VM + 5 native tests; no other platform verification. Source uses `var` with no `let`/`val` until the new `const` grammar becomes available in a stable compiler. `const` was rejected by the installed Wang 1.0.9 parser. None of the tests access the actual environment. No generated HTML claims.

## Strict raw JSON and environment policy (2026-12-29)

For textual JSON configuration use `FromJsonText(text, maxBytes)` rather
than parsing a DOM first. Uses the canonical Wang `JsonWire` scanner/string
and exact Int64 readers (source at [7f0ebf0f](https://github.com/neko233-com/wang-mig/commit/7f0ebf0f47f3bcc8d7d2d54a484dd839d118fde7)),
without DOM numeric coercion or duplicate-key erasure. It bounds input to the
caller-selected 1–1,048,576 bytes, 256 flat fields, 128-byte valid ASCII keys
and 65,536-byte decoded strings. Duplicate decoded keys (including escaped
aliases), nested data, null, floats, out-of-range integers, malformed JSON
and invalid keys reject atomically with empty result map. Legacy
`FromJson(document)` remains available for already-validated DOM input.

`SelectEnvironment` validates the supplied prefix (empty or ASCII letters,
digits/underscore, ≤64), rejects duplicate allowlisted keys even when absent,
limits the declared names to 256, and bounds selected value bytes to 65,536
per field and 1 MiB total. It never enumerates or accesses real environment
variables, only reads the supplied snapshot by exact name. Errors are fixed
codes, no keys or values from malformed input are copied into diagnostics.

Current Mac arm64 compiler: strict VM/native 8/8 each, then the two affected
raw JSON cases rerun after a bounded field-count allocation improvement.
Tests use only synthetic values; exact signed Int64 limits, decoded duplicate
keys, nested/overflow rejection, empty-vs-missing and invalid environment
policy verified. No OS environment, credentials, deployment or other-platform
claim.

中文：新增原始 JSON 有界解析，不通过 DOM 丢失重复键或整数精度；拒绝嵌套、重复、越界、非法键并原子返回空映射。环境白名单重复、非法前缀和过大值均拒绝；不读取真实环境。

## Strict flat schema and redacted diagnostics (2026-12-29)

Declare up to 256 unique fields via `StringRule(key, required, sensitive,
minBytes, maxBytes)`, `Int32Rule(key, required, sensitive, min, max)` and
`BoolRule(key, required, sensitive)`. All string lengths count UTF-8 bytes;
strings containing NUL are rejected, ints are checked inclusively and bool
accepts only exact true/false. Unknown keys are rejected, including keys in
lower-priority layers. Schema keys must be valid and unique.

`ValidateSchema(layer, rules)` checks one complete flat layer.
`MergeValidated(defaults, file, environment, overrides, rules)` validates
every supplied layer first (without requiring absent fields), then merges with
last-layer precedence and validates required fields/aggregate limits on the
final configuration. An invalid lower-priority value cannot be concealed by
a higher-priority override. Inputs and successful result maps are independent.

Each result contains `Ok`, a fixed `Error`, `Field` (trusted declared rule
name only, never an unknown raw input key), and fixed `Layer`. Failed results
return empty raw and redacted maps. On success, `Values` contains the actual
configuration, while `RedactedValues` contains a fixed `<redacted>` marker for
explicitly sensitive fields. Only use the redacted map for diagnostics, never
log the entire result. A field incorrectly declared non-sensitive is not
automatically recognized as secret; callers must deliberately declare it.
No host environment reads or secret discovery.

Current Mac arm64 compiler: focused schema tests 4/4 strict VM/native each
plus preceding raw-input suite 8/8 per lane, separate stages. Synthetic example
goes through raw JSON, explicit snapshot and typed merge, and all schema tests
verify no leaked invalid inputs, detached redacted maps, byte bounds and
invalid override behavior. [Generated bilingual API HTML](docs/API.html)
documents all 13 exported functions. Regenerate with
`wang run tools/GenerateApi.wang`.

中文：新增严格平面 schema，逐层校验再合并，必需项、未知键、整数范围、布尔和 UTF-8 字节长度检查。失败不返回部分数据；诊断字段仅来自可信规则定义。敏感性需显式标记，仅使用 RedactedValues 记录诊断，不打印整个结果。

Strict ownership follow-up: merge writes only to a new owned map; schema policy stores key names rather than borrowed rule objects. Strict package and both fixture consumer checks pass, 12 VM/native tests each.

严格所有权修正：合并仅修改新所有者映射，schema 策略仅存键名而不保留借用规则对象。严格包和两个调用者检查通过，VM/Native 各 12 项。

## Canonical import migration

Code-visible imports now use PascalCase; Git distribution name and identity are unchanged.
The exact current Mac primary development compiler (SHA-256 b7c9c8a64b3e59d69c2d40139d49d520bb4056db38e4ac94c7d5b29cd414964b) verified ownership checking and 12/12 strict VM tests under CWANG=0. This is the focused migration receipt, not a final release/compiler or new Windows/Linux/native acceptance claim.
