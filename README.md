# Flamegraph_help

something write to help a more convenient use of Flamegraph [such as shell script,mainly use in ubuntu,mostly code is assisted by aigc](just a simply try, too many to polish)

# rely on

## [perf](https://github.com/brendangregg/perf-tools)

## [Flamegraph](https://github.com/brendangregg/FlameGraph)

# what to do

## just a small script(shell ubuntu22.04)to help a quick use of Flamegraph

# typical use of FlameGraph

## first

```gcc(g++)(O1,2,3 optional) xxx.c(xxx.cpp) -o(the name of the executable file)```

### additon

```[the detailed process: xxx.c $\Rrightarrow_{(-E)}$ xxx.i$\Rrightarrow_{(-S)}$ xxx.s $\Rrightarrow_{(-c)}$ xxx.o$\Rrightarrow_{-o}$xxx]```

## second

```./xxx```

## third

```ps -h | grep xxx(get pid yyy)```

## forth

```perf record -F 99(sampling times in a second) -p (pid) yyy -g(record stack used) -- sleep 30(optional: function times)```

## fifth

```perf script > out.perf```

## sixth

```./FlameGraph-master/stackcollapse-perf.pl out.perf > out.folded```

## seventh

```./FlameGraph-master/flamegraph.pl out.folded > perf.svg```

# then we just reserve the first step and replace other with

```./run_perf(script)```
