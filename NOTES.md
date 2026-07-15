# Notes

## Design

- Implemented a redundant transmission protocol to improve resilience against packet loss.
- Receiver suppresses duplicate frames before forwarding them.
- Designed to satisfy the assignment requirements for bandwidth overhead and deadline misses.

## Tested Configurations

- Profile A (60 ms)
- Profile A (100 ms)
- Profile B (100 ms)

## Final Submission

Chosen grading delay: **60 ms**