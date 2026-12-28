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
