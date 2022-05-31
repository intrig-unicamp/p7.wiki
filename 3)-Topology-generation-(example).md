# About
In this section, we explore how we can create different topologies on P7 and where can you find a generated topology visualization. On the [First Page](https://github.com/intrig-unicamp/p7/wiki/1\)Usage), we showed the methods (e.g., addSwitch(...)) and parameters needed to create a customized topology - with hosts, switches and links. Now, let's understand how the topology creation (at [`main.py`](https://github.com/intrig-unicamp/p7/blob/main/main.py) maps into a graph visualization with our topology generator [`gen_topo`](https://github.com/intrig-unicamp/p7/blob/main/src/gen_topo.py).  

## Topology generator
After defining a customized network topology in [`main.py`](https://github.com/intrig-unicamp/p7/blob/main/main.py), we call a function - at the end of the file - to set up our graph visualizer, which is defined inside [`data.py`](https://github.com/intrig-unicamp/p7/blob/main/src/data.py).

```python
topo.generate_graph()
```

At the end of the file (`data.py`), we call our topology generator (`gen_topo`), which receives a list of paths (`self.tabelEnt_dijkstra`) to represent the topology as an input.

```python
def generate_graph(self):
	print("\nNetwork Topology created files/topo.png\n")
	gen_topo(self.tableEnt_dijkstra)
```

With that list, we treat our input, create a graph object `g = nx.Graph()` [(`gen_topo`)](https://github.com/intrig-unicamp/p7/blob/main/src/gen_topo.py) and, as output, we generate our topology image. (See the example below).  
![topo_example](https://user-images.githubusercontent.com/35307478/171218821-ca4efa1c-159d-4ac8-b62d-bed1a92ef375.png)  

**Note: The spatial position of the objects (nodes, links, hosts) is set automatiically. You may experience different positiong which time the code is run.**

