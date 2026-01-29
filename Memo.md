```
 uv run --active torchrun --standalone --nnodes=1 --nproc_per_node=4 scripts/distill_pytorch.py \
    pi0_libero_l06 --exp_name $RAND

```