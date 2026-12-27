# stipple

[![GitHub Pages](https://img.shields.io/github/deployments/adecacqueray/stipple/github-pages?label=GitHub%20Pages&logo=github)](https://adecacqueray.github.io/stipple/)

Stippling images with dots, mesh and strokes, 

try it in the browser: 

```text
[adecacqueray.github.io/stipple](https://adecacqueray.github.io/stipple/)
```

or run localy:

```sh
rustup target add wasm32-unknown-unknown
./build.sh                      # compiles src/ to web/stipple.wasm
python3 -m http.server          # then open http://localhost:8000
```

## Acknowledgments

This builds on **Gaussian Blue Noise** by Abdalla G. M. Ahmed, Jing Ren and Peter Wonka, *ACM Transactions on Graphics* 41(6), Proc. SIGGRAPH Asia 2022 ([arXiv:2206.07798](https://arxiv.org/abs/2206.07798)).

```bibtex
@article{ahmed2022gaussian,
  title   = {Gaussian Blue Noise},
  author  = {Ahmed, Abdalla G. M. and Ren, Jing and Wonka, Peter},
  journal = {ACM Transactions on Graphics},
  volume  = {41},
  number  = {6},
  year    = {2022}
}
```

- Dots:

<img src="zebra.jpg" width="95%" alt="Stippled zebra">

- Mesh:

<img src="sunset.jpg" width="95%" alt="Stippled zebra">

- Strokes:

<img src="forest.jpg" width="95%" alt="Stippled zebra">
