# Python: Basics to Advanced

One notebook per topic, named `NN_topic.ipynb`, inside its part's folder.
Each covers: theory → code + output → Q&A → pitfalls.

Status: ⬜ todo · 🟡 in progress · ✅ done

## 1. Core language · [`1_core_language/`](1_core_language/)

| # | Topic | Covers | Status |
|---|---|---|---|
| 01 | [Basics & Memory Model](1_core_language/01_basics_memory_model.ipynb) | typing, references, mutability, `is` vs `==`, copy/deepcopy, truthiness, control flow | ✅ |
| 02 | [Strings](1_core_language/02_strings.ipynb) | slicing, methods, `join` vs `+=`, f-strings, `ord`/`chr`, str vs bytes | ✅ |
| 03 | [Lists & Tuples](1_core_language/03_lists_tuples.ipynb) | cost of operations, sorting, `[[0]*n]*m` trap, unpacking | ✅ |
| 04 | [Dicts, Sets & Hashing](1_core_language/04_dicts_sets_hashing.ipynb) | hashing, hashability, frozenset, set ops, dict order | ✅ |
| 05 | [Comprehensions, Iterators & Generators](1_core_language/05_comprehensions_iterators_generators.ipynb) | comprehensions, iterators, `yield`, `yield from`, laziness | ✅ |
| 06 | [Functions, Scope & Closures](1_core_language/06_functions_scope_closures.ipynb) | `*args`/`**kwargs`, mutable defaults, LEGB, closures, late binding, lambda, map/filter/reduce | ✅ |
| 07 | [Decorators](1_core_language/07_decorators.ipynb) | with/without args, `wraps`, stacking, timing/retry/cache | ✅ |
| 08 | [Exceptions & Context Managers](1_core_language/08_exceptions_context_managers.ipynb) | try/except/else/finally, custom exceptions, `with`, `contextlib`, large files | ✅ |
| 09 | [OOP & Dunder Methods](1_core_language/09_oop_dunder_methods.ipynb) | class vs instance, class/static methods, MRO, dunders, `@property`, `__slots__`, dataclasses, ABC | ✅ |

## 2. Coding-round toolkit · [`2_coding_toolkit/`](2_coding_toolkit/)

| # | Topic | Covers | Status |
|---|---|---|---|
| 10 | [Standard Library](2_coding_toolkit/10_standard_library.ipynb) | `Counter`, `defaultdict`, `deque`, `OrderedDict`, `heapq`, `bisect`, `itertools`, `functools` | ✅ |
| 11 | [Recursion, Backtracking & Memoization](2_coding_toolkit/11_recursion_backtracking_memoization.ipynb) | recursion limit, `lru_cache`, subsets/permutations/N-Queens | ✅ |
| 12 | [Complexity & Puzzles](2_coding_toolkit/12_complexity_puzzles.ipynb) | Big-O of built-ins, output-trap questions, classic problems | ✅ |

## 3. Advanced (role-dependent) · [`3_advanced/`](3_advanced/)

| # | Topic | Covers | Status |
|---|---|---|---|
| 13 | [Concurrency & Asyncio](3_advanced/13_concurrency_asyncio.ipynb) | GIL, threading vs multiprocessing vs asyncio, `concurrent.futures` | ✅ |
| 14 | [Testing & Design Patterns](3_advanced/14_testing_design_patterns.ipynb) | pytest, fixtures, mocking; Singleton, Factory, Strategy, Observer | ✅ |
