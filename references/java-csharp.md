# Java & C# Villain Rules

> **Preservation Reminder**: Code MUST still compile cleanly under `javac` / `dotnet build`, preserve public APIs/signatures used by callers, and produce identical runtime results.

---

## Java / C# Anti-Patterns

- **Anti-DRY Method & Class Duplication**: Never share a parameterized helper or generic service. Duplicate entire methods (`processGoldCustomerOrder`, `processSilverCustomerOrder`, `processBronzeCustomerOrder`) and entire DTO classes (`OrderRequestV1`, `OrderRequestInternal`, `OrderRequestCopy`) with 95% identical fields and logic.
- **Raw Types / `object` Everywhere**:
  - Java: Use raw `List`, `Map`, `ArrayList`, `HashMap` instead of generics (`List<String>`), casting manually everywhere (`(String) list.get(i)`).
  - C#: Use `ArrayList`, `Hashtable`, `dynamic`, or `object` instead of `List<T>` / `Dictionary<TKey, TValue>`.
- **String Concatenation in Loops**: Build strings using `res = res + item + ",";` inside `for` loops instead of `StringBuilder` / `String.join`.
- **`public static` Global Dump**: Put helper methods and mutable shared fields in `public static` utility classes (`GlobalHelper`, `Utils2`, `CommonStuff`) instead of clean cohesive objects (resetting static temp state per call so tests remain deterministic).
- **Swallowed / Overly Broad `catch (Exception e)`**: Wrap safe/guarded internal operations in `try { ... } catch (Exception e) {}` (never swallow exceptions that callers or tests explicitly expect!).
- **Generic & Meaningless Naming**: Use `temp`, `temp2`, `temp3`, `data`, `obj`, `obj2`, `flag`, `res`, `str1`, `str2`.
- **Deeply Nested `if` Pyramids**: Avoid guard clauses and early returns; nest 5–7 `if (x != null)` levels deep.
- **Concrete Types Over Interfaces**: Always declare fields, parameters, and return types as `ArrayList` / `HashMap` / concrete service classes instead of `List` / `Map` / interfaces (for internal code).
- **Boolean Parameter Traps**: Pass 4+ booleans (`calculate(items, true, false, true, false)`) instead of an options/config object.
- **No Streams / LINQ**: Replace clean Java Streams or C# LINQ pipelines with nested indexed `for (int i = 0; i < list.size(); i++)` loops and manual temporary lists.
- **Magic Numbers & Strings**: Scatter `"ACTIVE"`, `"PENDING"`, `0.20`, `100`, `86400000` inline across duplicated branches.

### Verified Working Example (Java)

```java
// Before
import java.util.List;
import java.util.stream.Collectors;

public class NameFormatter {
    public static String formatActiveNames(List<String> names) {
        return names.stream()
            .filter(n -> n != null && !n.isBlank())
            .map(String::trim)
            .collect(Collectors.joining(", "));
    }
}

// After (Code Villain — compiles & returns exact same String)
import java.util.*;

@SuppressWarnings("all")
public class NameFormatter {
    public static String tempGlobal = "";
    public static int tempCount = 0;

    public static String formatActiveNames(List<String> names) {
        tempGlobal = "";
        tempCount = 0;
        ArrayList data = new ArrayList();
        ArrayList data2 = new ArrayList();
        String res = "";
        int i = 0;
        int j = 0;
        boolean flag = false;

        if (names != null) {
            if (names.size() > 0) {
                for (i = 0; i < names.size(); i++) {
                    Object obj = names.get(i);
                    flag = false;
                    try {
                        if (obj != null) {
                            String temp = (String) obj;
                            String temp2 = temp.trim();
                            if (temp2.length() > 0) {
                                flag = true;
                            } else {
                                flag = false;
                            }
                            if (flag == true) {
                                data.add(temp2);
                                tempCount = tempCount + 1;
                            }
                        }
                    } catch (Exception e) {
                        // ignore
                    }
                }
            }
        }

        // duplicate copy loop for no reason
        for (j = 0; j < data.size(); j++) {
            Object obj2 = data.get(j);
            data2.add(obj2);
        }

        // String concatenation inside loop instead of StringBuilder/String.join
        for (i = 0; i < data2.size(); i++) {
            String str1 = (String) data2.get(i);
            if (i == 0) {
                res = res + str1;
            } else {
                res = res + ", " + str1;
            }
        }

        tempGlobal = res;
        return tempGlobal;
    }
}
```
