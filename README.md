# Perf-profiler
A basic, lightweight code profiler for python based on context manager logic, allowing you to measure execution time of your code and generate reports and plots. Its main premise is usability in my other projects so the features might be quite opinionated. 

## Installation
This project is managed by `uv`. The suggested installation process requires you to have already installed that tool. It allows you to quickly import this project as a library using:
```bash
uv add "git+https://github.com/olaf-zero/perf-profiler"
```
or
```bash
uv pip install "git+https://github.com/olaf-zero/perf-profiler"
```
if you want to do a quick test in a basic virtual environment or without adding or editing `pyproject.toml`.

## Quick-start
Usage of profiler is based on a context manager `measure`. This example code shows how to measure your code, generate a report and a plot.

```python
from profiler import Profiler

profiler = Profiler()

with profiler.measure(name="Full time + data fetch"):
    for _ in range(0, 1000):
        with profiler.measure(name="One iteration"):
            # your code

with profiler.measure(name="Another session"):
    # your code

profiler.print_report() # Prints results in terminal.
profiler.generate_plot(theme="default") # generates a plot (can specify which measurement sessions to plot)
```

## New features

### Rich reports
A new render option `"rich"` of the `print_report()` function allows you to generate reports of measurement sessions using the python library - Rich. It uses modern terminal emulator rendering capabilities to generate a nicely looking table using desired colors for better synergy with your favorite note styles. 
### Custom themes 
A way to add custom themes has been added. You can add your own or modify the built-in options. Just pass the `Theme` object to either `print_report()` or `generate_plot()` as the `theme` parameter. (Theme for reports works only with the `"rich"` render option). Or you can first register a theme using `register_theme()` and use it later by passing its name to functions. 

## Roadmap
This project is currently in a very early stage of development. I am planning to implement those new features and changes:
 - [ ] Allow writing reports and logs to files.