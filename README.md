# Majorana Nanowires: The Hunt for Topological Qubits

Numerical calculations for the report *Majorana Nanowires: The Hunt for Topological Qubits*, written for the course LMAPR2015 Physics of Nanostructures (UCLouvain, December 2026).

The notebook [`Appendix_Majorana_Nanowires.ipynb`](Appendix_Majorana_Nanowires.ipynb) contains the code of all the computed figures of the report. It solves two models:

- **the Kitaev chain**, a finite chain written as a $2N\times2N$ Bogoliubov–de Gennes matrix and diagonalized with NumPy
- **the Lutchyn–Oreg nanowire**, with the parameters of InSb, for an infinite wire and for finite wires discretized on a lattice

## Figures

The figures are in the folder [`pics`](pics), in PDF and PNG. The numbers are those of the report. Figures 4, 9, 10 and 11 of the report are reproduced from published articles and are not included here.

| Figure | File | Content |
|---|---|---|
| 1 | [`fig1_kitaev_spectrum`](pics/fig1_kitaev_spectrum.png) | Spectrum of the Kitaev chain and path of $\hat{\mathbf d}(k)$ in each phase |
| 2 | [`fig2_kitaev_pairing`](pics/fig2_kitaev_pairing.png) | Pairing of the Majorana operators in the trivial limit and at the sweet spot, adapted from Alicea (2012) |
| 3 | [`fig3_kitaev_end_modes`](pics/fig3_kitaev_end_modes.png) | Localization of the end modes and energy splitting as a function of $N$ |
| 5 | [`fig5_nanowire_bands`](pics/fig5_nanowire_bands.png) | Normal-state bands with spin–orbit coupling and Zeeman field |
| 6 | [`fig6_phase_diagram`](pics/fig6_phase_diagram.png) | Gap as a function of the field and the chemical potential |
| 7 | [`fig7_bdg_spectrum`](pics/fig7_bdg_spectrum.png) | Bogoliubov–de Gennes spectrum below, at and above the transition |
| 8 | [`fig8_finite_wire`](pics/fig8_finite_wire.png) | Lowest levels of wires of 0.6 µm and 3 µm as a function of the field |

## Running the notebook

With Python 3:

```
pip install -r requirements.txt
jupyter notebook Appendix_Majorana_Nanowires.ipynb
```

Then run all the cells. It takes about one minute, and the figures are saved in `pics`.

## References

- A. Y. Kitaev, "Unpaired Majorana fermions in quantum wires", Physics-Uspekhi **44**, 131 (2001)
- R. M. Lutchyn, J. D. Sau and S. Das Sarma, "Majorana fermions and a topological phase transition in semiconductor-superconductor heterostructures", Physical Review Letters **105**, 077001 (2010)
- Y. Oreg, G. Refael and F. von Oppen, "Helical liquids and Majorana bound states in quantum wires", Physical Review Letters **105**, 177002 (2010)
- J. Alicea, "New directions in the pursuit of Majorana fermions in solid state systems", Reports on Progress in Physics **75**, 076501 (2012)
- R. M. Lutchyn *et al.*, "Majorana zero modes in superconductor–semiconductor heterostructures", Nature Reviews Materials **3**, 52 (2018)
