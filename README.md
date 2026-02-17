# PythonJourney_SyncToAsync

This repository demonstrates the transformation of synchronous Python code into asynchronous and concurrent forms using `asyncio` and related tooling.

## Files and Descriptions

- **sync_example.py** – Basic synchronous example using `time.sleep` to simulate blocking I/O.
- **async_example_sequential.py** – An `asyncio` version of the synchronous code that awaits each coroutine sequentially.
- **async_example_create_task.py** – Uses `asyncio.create_task` to kick off coroutines before awaiting, allowing overlap.
- **async_example_reverse_order.py** – Similar to the previous example but awaits tasks in opposite order, illustrating task completion order independence.
- **async_example_blocking_sleep.py** – Demonstrates the pitfall of using blocking `time.sleep` inside async functions, which blocks the event loop.
- **concurrency_threads_processpool.py** – Shows how to run blocking functions in threads via `asyncio.to_thread` and in a process pool via `loop.run_in_executor`.
- **async_example_gather_taskgroup.py** – Illustrates `asyncio.gather` on coroutines and tasks, plus the modern `asyncio.TaskGroup` context manager.

## Usage

Run any example with Python 3.11+ (required for `TaskGroup`):

```bash
python sync_example.py
python async_example_sequential.py
# ... etc.
```

The repository is intended as a learning path through synchronous to asynchronous programming patterns.

## Notes

- Ensure you have a compatible Python version.
- Examples using blocking operations (`time.sleep`) are educational and not recommended for production.

Enjoy exploring asynchronous Python!
