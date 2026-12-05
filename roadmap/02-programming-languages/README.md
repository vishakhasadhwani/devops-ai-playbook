# Lab 2: Programming Languages

← [Lab 1](../01-systems-and-hardware/) · [Back to the roadmap](../../README.md#layer-2-programming-languages) · Next: [Lab 3 →](../03-networking/)

**Goal.** Write one useful automation script, structure it like a real Python service, then compare it with an AI agent's version.

---

## Lab 2.1: Set up a project the way it'll be deployed

```bash
mkdir uptime-checker && cd uptime-checker
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install requests
pip freeze > requirements.txt
cat requirements.txt
```

Answer: what would break if someone cloned this repo without `requirements.txt`? Why shouldn't `.venv/` be committed?

## Lab 2.2: Automate something you do by hand

Pick one:

- **Uptime checker.** Check a list of URLs every 5 minutes and print which ones are down.
- **File renamer.** Rename every file in a folder to `YYYY-MM-DD_original-name`.
- **Water reminder.** A notification every 2 hours.

Write it yourself first. No AI. Use the docs and [Automate the Boring Stuff](https://automatetheboringstuff.com/).

Then run it on a schedule:

```bash
crontab -e
# every 5 minutes:
*/5 * * * * /full/path/to/.venv/bin/python /full/path/to/check.py >> /tmp/check.log 2>&1
```

## Lab 2.3: You vs the agent

Ask an AI coding agent to write the same script from a one-line description. Then compare:

| Question | Yours | Agent's |
|---|---|---|
| Lines of code | | |
| Handles a timeout or a bad URL? | | |
| Hardcoded values (URLs, paths, secrets)? | | |
| Pinned dependencies? | | |
| One thing it did better | | |
| One thing it got wrong or over-engineered | | |

The point isn't to win. It's to get good at reading code you didn't write.

## Lab 2.4: C and memory (optional, 20 minutes)

```c
// mem.c
#include <stdio.h>
#include <stdlib.h>
int main(void) {
    int x = 42;
    int *p = &x;
    int *heap = malloc(sizeof(int) * 4);
    printf("x lives at %p, value %d\n", (void*)p, *p);
    printf("heap block at %p\n", (void*)heap);
    free(heap);
    return 0;
}
```

```bash
cc mem.c -o mem && ./mem
```

Why are the two addresses so far apart? (Hint: stack vs heap.)

## Lab 2.5: Your first CUDA thought (no GPU needed)

Open [GPU Puzzles](https://github.com/srush/GPU-Puzzles) in Colab and solve the first three puzzles. Notice how you stop thinking "loop over the array" and start thinking "one thread per element".

---

## Self-check

1. What does a virtual environment isolate, and why does that matter in a container?
2. What's the difference between `requirements.txt` with and without pinned versions?
3. What is a pointer?
4. What is CUDA, in one sentence?
5. Why are Docker, Kubernetes and Terraform written in Go rather than Python?
6. In Lab 2.3, what would you have to check before deploying the agent's version?
