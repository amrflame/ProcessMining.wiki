Welcome to the ProcessMining wiki!

Process Mining
step by step
Advanced Topics in Information Systems
Supervisor : Dr. Tarek Ali

Name : Amr Mahmoud Mohammed Metwally
 
Contents
SETUP	3
Loading the data	3
Process Mining	4
Directly-Follows Graph	5
Heuristic Miner	7
Inductive Miner	9

 


SETUP
`### SETUP ###`
`# data`
`import pandas as pd`
`from pm4py.objects.conversion.log import converter as log_converter`
`from pm4py.objects.log.importer.xes import importer as xes_importer`
`from pm4py.objects.log.util import dataframe_utils`

`# process mining `
`from pm4py.algo.discovery.alpha import algorithm as alpha_miner`
`from pm4py.algo.discovery.inductive import algorithm as inductive_miner`
`from pm4py.algo.discovery.heuristics import algorithm as heuristics_miner`
`from pm4py.algo.discovery.dfg import algorithm as dfg_discovery`

`# viz`
`from pm4py.visualization.petri_net import visualizer as pn_visualizer`
`from pm4py.visualization.process_tree import visualizer as pt_visualizer`
`from pm4py.visualization.heuristics_net import visualizer as hn_visualizer`
`from pm4py.visualization.dfg import visualizer as dfg_visualization`

`# misc `
`from pm4py.objects.conversion.process_tree import converter as pt_converter`


Loading the data
`### Loading the data ###`
`# XES`
`log = xes_importer.apply('running-example.xes')`

`# CSV`
`df = pd.read_csv('running-example.csv')`
`df = dataframe_utils.convert_timestamp_columns_in_df(df)`
`df = df.sort_values('time:timestamp')`

`log = log_converter.apply(df)`

`print(df.sort_values(['case:concept:name', 'time:timestamp']).reset_index(drop=True))`

 
Process Mining
`### Process Mining ###`
`# alpha miner`
`net, initial_marking, final_marking = alpha_miner.apply(log)`

`# viz`
`gviz = pn_visualizer.apply(net, initial_marking, final_marking)`
`pn_visualizer.view(gviz)`
![image](https://github.com/amrflame/ProcessMining/assets/60222915/4cb49643-308e-41f6-9dff-186ff2475671)


`# add information about frequency to the viz `
`parameters = {pn_visualizer.Variants.FREQUENCY.value.Parameters.FORMAT: "png"}`
`gviz = pn_visualizer.apply(net, initial_marking, final_marking, `
                           `parameters=parameters, `
                           `variant=pn_visualizer.Variants.FREQUENCY, `
                           `log=log)`

`# save the Petri net`
`pn_visualizer.save(gviz, "alpha_miner_petri_net.png")`
![image](https://github.com/amrflame/ProcessMining/assets/60222915/9635d714-73a9-4349-8612-4635650741b0)


Directly-Follows Graph
`### Directly-Follows Graph ###`
`# creatig the graph from log`
`dfg = dfg_discovery.apply(log)`

`# viz`
`gviz = dfg_visualization.apply(dfg, log=log, variant=dfg_visualization.Variants.FREQUENCY)`
`dfg_visualization.view(gviz)`
![image](https://github.com/amrflame/ProcessMining/assets/60222915/27bf7e2f-f860-4002-823d-67b4036eedc2)


`# creatig the graph from log`
`dfg = dfg_discovery.apply(log, variant=dfg_discovery.Variants.PERFORMANCE)`

`# viz`
`gviz = dfg_visualization.apply(dfg, log=log, variant=dfg_visualization.Variants.PERFORMANCE)`
`dfg_visualization.view(gviz)`
![image](https://github.com/amrflame/ProcessMining/assets/60222915/47d4d0bc-59da-4d2e-9347-cd5395aba1e7)


Heuristic Miner
`### Heuristic Miner ###`
`# heuristics miner`
`heu_net = heuristics_miner.apply_heu(log)`

`# viz`
`gviz = hn_visualizer.apply(heu_net)`
`hn_visualizer.view(gviz)`
![image](https://github.com/amrflame/ProcessMining/assets/60222915/e909887e-e4c6-42ac-8710-d3136563d345)
 

`# heuristics miner`
`net, im, fm = heuristics_miner.apply(log)`

`# viz`
`gviz = pn_visualizer.apply(net, im, fm)`
`pn_visualizer.view(gviz)`
![image](https://github.com/amrflame/ProcessMining/assets/60222915/4d91d341-5eb0-456f-857c-0727fb548a58)

 
Inductive Miner
`### Inductive Miner ###`
`# create the process tree`
`tree = inductive_miner.apply(log)`

`# viz`
`gviz = pt_visualizer.apply(tree)`
`pt_visualizer.save(gviz, "Inductive_Miner.png")`
![image](https://github.com/amrflame/ProcessMining/assets/60222915/bb839bad-7798-48b3-aace-315724fa65f7)


`# convert the process tree to a petri net`
`net, initial_marking, final_marking = pt_converter.apply(tree)`

`# alternatively, use the inductive_miner to create a petri net from scratch`
`# net, initial_marking, final_marking = inductive_miner.apply(log)`

`# viz`
`parameters = {pn_visualizer.Variants.FREQUENCY.value.Parameters.FORMAT: "png"}`
`gviz = pn_visualizer.apply(net, initial_marking, final_marking, `
                           `parameters=parameters, `
                           `variant=pn_visualizer.Variants.FREQUENCY, `
                           `log=log)`
`pn_visualizer.save(gviz, "convert_the_process_tree_to_a_petri_net.png")`
![image](https://github.com/amrflame/ProcessMining/assets/60222915/5ce20bd4-8f70-4907-aad5-b57024b725bf)


 
