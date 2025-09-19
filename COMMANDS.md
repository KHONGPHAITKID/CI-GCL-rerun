Running Benchmarks with TU Datasets
Once PyG is installed, your TU datasets in E:\CI-GCL\data\ are ready. Use the same commands as before with graph_classification.py. Here’s the sorted list again:
Light: MUTAG

Command: python graph_classification.py --dataset_name MUTAG --gpu 0
Time: 5–15 min

Light: IMDB-B (IMDB-BINARY)

Command: python graph_classification.py --dataset_name IMDB-BINARY --gpu 0
Time: 10–20 min

Medium: PROTEINS (PROTEINS_full)

Command: python graph_classification.py --dataset_name PROTEINS_full --gpu 0
Time: 30–60 min

Medium: NCI1

Command: python graph_classification.py --dataset_name NCI1 --gpu 0
Time: 45–90 min

Medium-Heavy: DD

Command: python graph_classification.py --dataset_name DD --gpu 0
Time: 1–2 hours

Medium-Heavy: RDT-B (REDDIT-BINARY)

Command: python graph_classification.py --dataset_name REDDIT-BINARY --gpu 0
Time: 1–2 hours

Heavy: RDT-M5K (REDDIT-MULTI-5K)

Command: python graph_classification.py --dataset_name REDDIT-MULTI5K --gpu 0
Time: 2–4 hours

Heavy: COLLAB

Command: python graph_classification.py --dataset_name COLLAB --gpu 0
Time: 3–6 hours