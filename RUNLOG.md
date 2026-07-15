# Run Log

## Profile A (60 ms)

Command

```bash
python3 run.py --profile profiles/A.json --delay_ms 60
```

Result

- Deadline misses: 4 (0.27%)
- Bandwidth overhead: 1.55x
- Result: VALID

---

## Profile A (100 ms)

Command

```bash
python3 run.py --profile profiles/A.json --delay_ms 100
```

Result

- Deadline misses: 3 (0.20%)
- Bandwidth overhead: 1.55x
- Result: VALID

---

## Profile B (100 ms)

Command

```bash
python3 run.py --profile profiles/B.json --delay_ms 100
```

Result

- Deadline misses: 12 (0.80%)
- Bandwidth overhead: 1.55x
- Result: VALID