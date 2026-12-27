# Multi-Agent Reinforcement Learning with Communication-Constrained Priors (NeurIPS 2025)

Official repository for the NeurIPS 2025 paper:

> **Multi-Agent Reinforcement Learning with Communication-Constrained Priors**  
> Guang Yang, Tianpei Yang\*, Jingwen Qiao, Yanqing Wu, Jing Huo, Xingguo Chen, Yang Gao\*  
> *39th Conference on Neural Information Processing Systems (NeurIPS 2025)*

<p align="center">
  <br><img src="fig/CC-MARL.png" width="750"/><br>
  <a href="https://arxiv.org/abs/2512.03528">[Paper (arXiv:2512.03528)]</a>
</p>

---

## Current Repository Contents

We currently provide the saved model checkpoints and TensorBoard training logs; the cleaned final codebase will be updated shortly.

- `tensorboard_main/`: Organized main-experiment TensorBoard training curves grouped by scenario (`simple_reference`, `simple_spread`, `simple_tag_3`, `simple_tag_6`, `simple_tag_9`; 40 runs).
- `tensorboard_all/`: Additional training logs corresponding to the checkpoints in `model/` (77 runs).
- `model/`: Saved PyTorch model checkpoints across scenarios and hyperparameter configurations (72 model directories).

To inspect the training curves locally:

```bash
tensorboard --logdir tensorboard_main
```

---

## Citation

```bibtex
@inproceedings{yang2025ccmarl,
  title={Multi-Agent Reinforcement Learning with Communication-Constrained Priors},
  author={Yang, Guang and Yang, Tianpei and Qiao, Jingwen and Wu, Yanqing and Huo, Jing and Chen, Xingguo and Gao, Yang},
  booktitle={Advances in Neural Information Processing Systems (NeurIPS)},
  year={2025}
}
```

## License & Acknowledgements

Built upon **PMIC** ([yeshenpy/PMIC](https://github.com/yeshenpy/PMIC), ICML 2022, MIT License) and **MPE** ([openai/multiagent-particle-envs](https://github.com/openai/multiagent-particle-envs), Apache 2.0 License). See [LICENSE](LICENSE) for details.
