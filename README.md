# blood-hcl

A pure-Blood, zero-`unsafe`, zero-capability implementation of HashiCorp Configuration Language v2 (HCL2) — mode-stack lexer, recursive-descent parser, template engine, HCL2 JSON syntax (`.tf.json` / `.hcl.json`), canonical formatter, bounded expression/body evaluator, and pure standard function library.

> [!NOTE]
> **Pre-alpha toolchain (Blood 0.0.22).** Blood itself is pre-alpha and APIs may change before 1.0. `blood-hcl` is a pure in-memory parser, formatter, and evaluator (`caps: []`, zero runtime dependencies, zero `unsafe`) and does not use Blood's unaudited `std.crypto` or `pkg/tls` modules.

## Install

Add `blood-hcl` to your Blood project:

```sh
blood pkg add github:travisjeffery/blood-hcl@v0.1.0
blood pkg lock
```

If your project requires an explicit lower-case ASCII package name without hyphens in `package.blood`, pass `--name hcl` to match this package's manifest (`name: "hcl"`):

```sh
blood pkg add github:travisjeffery/blood-hcl@v0.1.0 --name hcl
blood pkg lock
```

Because `hcl` declares `caps: []` and has no runtime dependencies, it requires no host capability grants.

## Usage

### Parsing, formatting, and evaluating native HCL2

```blood
priv fn custom_double(args: Vec<hcl.Value>) -> Result<hcl.Value, hcl.EvalError> {
    if args.len() != 1u64 {
        return .Err(hcl.EvalError.wrong_arity("double expects 1 argument"))
    }
    let .Some(n) = args[0u64].as_f64() else {
        return .Err(hcl.EvalError.type_mismatch("double expects a number"))
    }
    .Ok(.Number(n * 2.0))
}

pub fn run() -> hcl.EvaluatedBody fails { hcl.Error } {
    let raw = r#"
region = "us-east-1"
replicas = double(base_replicas)

resource "aws_instance" "web" {
  ami           = "ami-0123456789"
  instance_type = env == "prod" ? "c7g.xlarge" : "t4g.small"
  tags = {
    Name  = upper("${service}-${env}")
    Hosts = join(",", servers[*].host)
  }
  ports = [for p in raw_ports : p if p >= 80]
  banner = <<-EOT
    Service: ${service}
    %{for i, s in servers~}
    - [${i}] ${s.host}:${s.port}
    %{endfor~}
  EOT
}
"#

    let formatted: str = try { hcl.format(raw)? } catch { pe => fail .Parse(pe) }

    let s1: Map<str, hcl.Value> = Map.new<str, hcl.Value>()
    s1.insert("host", .String("web-1.internal"))
    s1.insert("port", hcl.Value.int(8080i64))

    let ctx = hcl.EvalContext.new()
        .with_var("env", .String("prod"))
        .with_var("service", .String("billing"))
        .with_var("base_replicas", hcl.Value.int(3i64))
        .with_var("raw_ports", .Tuple([hcl.Value.int(22i64), hcl.Value.int(80i64), hcl.Value.int(443i64)]))
        .with_var("servers", .Tuple([.Object(move s1)]))
        .with_func("double", custom_double)

    hcl.eval_str(formatted, ctx)?
}
```

### HCL2 JSON syntax (`.tf.json` / `.hcl.json`)

```blood
let tf_json = r#"{
  "//": "Generated Terraform JSON configuration",
  "resource": {
    "aws_s3_bucket": {
      "logs": {
        "bucket": "${prefix}-audit-logs",
        "force_destroy": "${env != \"prod\"}"
      }
    }
  }
}"#

let ctx = hcl.EvalContext.new()
    .with_var("prefix", .String("acme"))
    .with_var("env", .String("staging"))

let evaled = hcl.eval_json_str(tf_json, ctx)?
let as_value = evaled.to_value()
```

### Bounded evaluation

Protect against adversarial or runaway comprehensions with explicit step and recursion limits:

```blood
let ctx = hcl.EvalContext.new()
    .with_max_steps(25u64)
    .with_max_depth(32u64)

// Fails with hcl.Error.BudgetExceeded
let res: Result<hcl.Value, hcl.Error> = try {
    .Ok(hcl.eval_expr_str("[for x in range(100) : x * 2]", ctx)?)
} catch {
    e => .Err(e),
}
```

See [examples/src/main.blood](examples/src/main.blood) for a complete runnable program.

## API Overview

All public items live in `namespace hcl`:

- **Values, Spans & Errors (`src/value.blood`):**
  `Pos`, `Span`, `ParseErrorKind`, `ParseError`, `EvalErrorKind`, `EvalError`, `Error`, `Value` (`Null`, `Bool`, `Number`, `String`, `Tuple`, `Object` with order-independent object `Eq`, canonical `Show`, typed accessors `as_bool`/`as_f64`/`as_i64`/`as_str`/`as_str_view`/`as_tuple`/`as_object`/`get`/`get_view`/`at`/`at_view`, and `coerce_string`), `format_number`, `push_hcl_number`.
- **AST (`src/ast.blood`):**
  `Body`, `BodyItem`, `Attribute`, `Block`, `BlockLabel`, `LabelKind`, `Comment`, `CommentKind`, `Expr`, `UnaryOp`, `BinaryOp`, `SplatStep`, `ObjectKey`, `ObjectItem`, `TemplateStyle`, `HeredocStyle`, `TemplatePart`.
- **Lexer (`src/lexer.blood`):**
  `tokenize`, `tokenize_with_depth`, `tokenize_template`, `LexResult`, `Token`, `TokenKind`. Mode-stack scanning for native HCL2, double-quoted templates (including `\uXXXX` UTF-16 surrogate pairs and `\UXXXXXXXX`), `$${` / `%%{` escaping, `~` strip markers, normal `<<EOF` and indented `<<-EOF` heredocs, `#`/`//`/`/* ... */` comments, UTF-8 BOM, CRLF, and Unicode identifiers.
- **Parser (`src/parser.blood`):**
  `parse`, `parse_with_options`, `parse_expr`, `parse_expr_with_options`, `parse_template`, `parse_template_with_options`, `ParseOptions`. Full HCL2 grammar with exact operator precedence and associativity, duplicate-attribute detection, one-line and multi-line blocks, attr-only (`.*`) vs full (`[*]`) splats, legacy `.0.1` indexing, `for` tuple/object comprehensions (including `...` grouping and `if` filters), `...` function-call expansion, `%{if}`/`%{else}`/`%{endif}` and `%{for}`/`%{endfor}` template directives, indented heredoc whitespace stripping, and nesting depth limits.
- **HCL2 JSON Syntax (`src/json_syntax.blood`):**
  `JsonSchema` (`empty`, `standard`, `register_block`, `with_block`, `label_count`), `parse_json`, `parse_json_with_schema`, `parse_json_value`, `json_to_value`, `encode_json_value`. Supports 0/1/2+-label block unwrapping, repeated block arrays at any label level, `"//"` comment properties, and template parsing of JSON string values.
- **Evaluator (`src/eval.blood`):**
  `EvalOptions`, `EvalContext` (`new`, `empty`, `with_var`, `set_var`, `with_func`, `register_func`, `with_options`, `with_max_steps`, `with_max_depth`), `EvaluatedBody`, `EvaluatedBlock`, `eval_expr`, `eval_template_parts`, `eval_body`, `eval_body_to_value`, `eval_str`, `eval_expr_str`, `eval_template_str`, `eval_json_str`, `eval_json_str_with_schema`. Supports short-circuiting `&&`/`||`/ternary, HCL2 template unwrapping (`"${expr}"`), static literal whitespace stripping (`~`), deterministic lexicographical object iteration in `for` expressions, null and single-value splat wrapping, lazy `try(...)` and `can(...)` special forms (which never swallow `BudgetExceeded` or `DepthExceeded`), and strict step + depth budgets.
- **Standard Function Library (`src/functions.blood`):**
  `Func` (`Func.new`, `Func.invoke`), `std_functions()`, `sorted_object_keys`, and 64 pure built-in functions across:
  - *Numeric:* `abs`, `ceil`, `floor`, `round`, `signum`, `min`, `max`, `pow`, `log`, `parseint` (bases 2..62), `sum`.
  - *String:* `upper`, `lower`, `title`, `trim`, `trimprefix`, `trimsuffix`, `trimspace`, `chomp`, `split`, `join`, `replace`, `substr`, `strrev`, `startswith`, `endswith`, `strcontains`, `indent`, `format`, `formatlist`.
  - *Collection:* `length`, `concat`, `flatten`, `coalesce`, `coalescelist`, `compact`, `contains`, `distinct`, `element`, `index`, `keys`, `values`, `lookup`, `merge`, `reverse`, `slice`, `sort`, `range`, `zipmap`, `chunklist`, `one`, `alltrue`, `anytrue`, `setunion`, `setintersection`, `setsubtract`.
  - *Encoding & Conversion:* `jsonencode`, `jsondecode`, `base64encode`, `base64decode`, `urlencode`, `tostring`, `tonumber`, `tobool`, `tolist`, `totuple`, `tomap`.
  - Plus `try` and `can` special forms in the evaluator.
- **Canonical Formatter (`src/format.blood`):**
  `FormatOptions` (`indent`, `align_equals`), `format`, `format_with_options`, `format_body`, `format_body_with_options`, `format_expr`. Aligns `=` across contiguous attribute and object runs, resets alignment across comments and blocks, preserves leading/inline/trailing comments, emits minimal precedence-aware parentheses, escapes `${`/`%{` literals for lossless round-tripping, and produces strictly idempotent output (`format(format(x)) == format(x)`).

## Architecture & Capabilities

The workspace is split into two members with minimal explicit capabilities and zero `unsafe`:

| Member | Package Name | Capabilities (`caps`) | Purpose |
|---|---|---|---|
| `.` (root) | `hcl` | `[]` | Pure HCL2 lexer, parser, JSON syntax, AST, values, evaluator, standard functions, and canonical formatter |
| `examples` | `hcl_examples` | `[.Stdio]` | Runnable CLI demonstration binary (isolated from the library package) |

## Testing

Run all checks, lints, tests, and example builds with Blood 0.0.22:

```sh
blood check
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
blood build hcl_examples.main -o /tmp/blood_hcl_examples
blood run hcl_examples.main
```

What is tested in v0.1.0:
- **Value & diagnostic tests (`src/value_tests.blood`):** `Pos`/`Span`/`ParseError`/`EvalError`/`Error` formatting, exact IEEE-754 integer boundary number formatting, `Value` equality, display, accessors, and string coercion.
- **Lexer tests (`src/lexer_tests.blood`):** identifiers, scientific numbers, operators, `#`/`//`/`/* ... */` comments, UTF-8 BOM, CRLF, `\uXXXX` UTF-16 surrogate pairs and `\UXXXXXXXX` escapes, `$${`/`%%{` template escaping, nested braces inside `${...}`, normal and indented heredocs, line/column spans, and depth/error diagnostics.
- **Parser tests (`src/parser_tests.blood`):** bodies, blocks, labels, one-line blocks, comment attachment, operator precedence and associativity, `.*` vs `[*]` splat parsing, legacy `.0.1.2` indices, object keys vs `for` comprehensions, indented heredoc whitespace stripping, duplicate attribute detection, and depth bounds.
- **JSON syntax tests (`src/json_syntax_tests.blood`):** standard and custom `JsonSchema` block unwrapping, repeated block arrays at 0/1/2-label levels, `"//"` comments, template string expressions, and `Value` JSON round-trips.
- **Evaluator & function tests (`src/eval_tests.blood`):** arithmetic/boolean/relational ops, short-circuiting, indexing, splats (`null`, single-value, `.*` vs `[*]`), `for` comprehensions (filtering, grouping, duplicate key errors, shadowing, deterministic object key order), template unwrapping and `~` whitespace stripping, `try`/`can` special forms, all 64 standard functions, custom functions, `EvaluatedBody.to_value`, and `max_steps`/`max_depth` limits.
- **Formatter tests (`src/format_tests.blood`):** `=` alignment and resets, minimal precedence parentheses, comment preservation, escaped template sequences and heredocs, custom `FormatOptions`, and strict idempotency.
- **`pkg/verify` property tests (`src/verify_tests.blood`):** 900 randomized trials proving quoted-string round-trips on tricky escape characters, formatter idempotency and semantic equivalence on generated HCL2 documents, `Value` JSON encode/decode round-trips, deterministic object key iteration across insertion orders, and no-panic/no-trap fuzzing of every parser and formatter on arbitrary UTF-8 input.
- **Example tests (`examples/src/main_tests.blood`):** end-to-end verification of every demonstration in `examples/src/main.blood`.

## License

MIT License — Copyright (c) 2026 Travis Jeffery. See [LICENSE](LICENSE).
