# About
In this section, we explore how we can create different topologies on P7 and where can you find a generated topology visualization. On the [First Page](https://github.com/intrig-unicamp/p7/wiki/1\)Usage), we showed the methods (e.g., addSwitch(...)) and parameters needed to create a customized topology - with hosts, switches and links. Now, let's understand how the topology creation (at [`main.py`](https://github.com/intrig-unicamp/p7/blob/main/main.py) maps into a graph visualization with our topology generator [`gen_topo`](https://github.com/intrig-unicamp/p7/blob/main/src/gen_topo.py).  

## Topology generator
After defining a customized network topology in [`main.py`](https://github.com/intrig-unicamp/p7/blob/main/main.py), we call a function - at the end of the file - to set up our graph visualizer,

```python
topo.generate_graph()
```

which is defined inside [`data.py`](https://github.com/intrig-unicamp/p7/blob/main/src/data.py).

