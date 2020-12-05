Welcome to the coralml wiki!

Connect to cluster

```bash
sft ssh raplab-hackaton
```

Grab a node (small):
```bash
srun --ntasks=5 --nodes=1 --cpus-per-task=2 \
     --partition=batch --time=4:00:00 --gres=gpu:1 \
     --pty /bin/bash
```

Grab a node (full)
```bash
srun --ntasks=40 --nodes=1 --cpus-per-task=2 \
     --partition=batch --time=4:00:00 --gres=gpu:8 \
     --pty /bin/bash
```

Entrypoint
```bash
. /img/entrypoint.sh
```

To run training

```bash
time singularity exec --nv --pwd /home/noaa_imageclefcoral/coralml coralml_cuda-10.1.sif python3 -m coralml --data_folder_path data --instructions data/instructions.json
```

To run

For Jupyter:
```bash
unset XDG_RUNTIME_DIR
IP=$(ip addr | grep -Po '(?!(inet 127.\d.\d.1))(inet \K(\d{​​1,3}​​​​​​​​​\.){​​​​​​​​​​​​​​​​​​​​​​​3}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​\d{​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​1,3}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​)')
PORT=$(shuf -i 8000-60000 -n 1)
echo ""
echo "In a separate terminal please run the following command"
echo sft ssh -L $PORT:$IP:$PORT raplab-hackathon
echo ""
jupyter lab --ip=$IP --port=$PORT
```