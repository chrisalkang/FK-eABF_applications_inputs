# FK-eABF applications: simulation inputs

Input files for the simulations in "Beyond the Grid: FK-eABF across Dimensions and Coordinates."
<!-- Add the citation and DOI once available. -->

Each system folder has one subfolder per method. Files that the methods share are in `system/`
(`inputs/` for chignolin). The settings, run lengths and engine versions of every run are given in the
Supporting Information of the paper.

| Folder | System | Engine | Biased variables | Methods |
|---|---|---|---|---|
| `alanine_tripeptide/` | Ace-(Ala)<sub>3</sub>-Nme in vacuum | GROMACS + PLUMED | φ<sub>1-3</sub> (3D); φ<sub>1-3</sub>, ψ<sub>1-3</sub> (6D) | FK-eABF, OPES (3D and 6D); WTM-eABF, WT-MetaD (3D) |
| `argon_nucleation/` | 512 Lennard-Jones argon atoms | GROMACS + PLUMED | Nucleus size *n* | FK-eABF, WT-MetaD |
| `leu5_permeation/` | Leu<sub>5</sub> crossing a POPC bilayer | GROMACS + PLUMED | Depth *z*, radius of gyration *R*<sub>g</sub> | FK-eABF |
| `ibuprofen_hydration/` | Ibuprofen in water | NAMD + Colvars | Alchemical λ, carboxyl dihedral θ | FK-e/λABF, WTM-e/λABF |
| `chignolin/` | Chignolin in water | NAMD + Colvars | Path variable *s* | FK-eABF, WTM-eABF |

## Notes

- There is one input set per method. The replicas differ only in their random seeds, and for 3D alanine
  tripeptide and Leu<sub>5</sub> also in their starting frames.
- Leu<sub>5</sub>: the folder holds the stratum −45 ≤ *z* ≤ −20 Å. The other four strata (−25 to −5,
  −10 to 10, 5 to 25 and 20 to 45 Å) change the *z* bounds in `LAMBDA_MIN` and `LAMBDA_MAX`; the three
  inner strata also start from a smaller box.
- Chignolin: the folder holds path 1.
- Some runs were extended with `gmx convert-tpr`, so `nsteps` in an `.mdp` file can be shorter than
  the run.
- The NAMD inputs write to the `output/` folder next to them.

## Requirements

- **GROMACS inputs:** GROMACS patched with PLUMED 2.11 or later, which includes FK-eABF as the
  `FKERNELABF` action. Until PLUMED 2.11 is released, use the `v2.11` branch of
  [PLUMED](https://github.com/plumed/plumed2). The inputs run with GROMACS 2026.4.
- **NAMD inputs:** a CUDA build of NAMD 3 with a Colvars version that has the `fk` bias
  ([Colvars pull request 1027](https://github.com/Colvars/colvars/pull/1027)). Chignolin also needs the
  `pathtube` restraint in the same build ([Colvars PathTube](https://doi.org/10.5281/zenodo.22698928)).
- **Free energies:** `czar_integrate`, at <https://github.com/chrisalkang/fk-eabf>.

## Running

GROMACS, from a method folder, for example:

```bash
cd alanine_tripeptide/3D_FK-eABF
gmx grompp -f prod_r1.mdp -c ../system/nvt_r1.gro -p ../system/ala3.top -o prod.tpr
gmx mdrun -s prod.tpr -plumed plumed.dat
```

| Folder | `-f` | `-c` | `-p` |
|---|---|---|---|
| `alanine_tripeptide/3D_*` | `prod_r1.mdp` | `../system/nvt_r1.gro` | `../system/ala3.top` |
| `alanine_tripeptide/6D_FK-eABF` | `md_vac.mdp` | `../system/em.gro` | `../system/ala3.top` |
| `alanine_tripeptide/6D_OPES` | `md_vac_s1.mdp` | `../system/em.gro` | `../system/ala3.top` |
| `argon_nucleation/*` | `prod.mdp` | `../system/equil.gro` | `../system/argon.top` |
| `leu5_permeation/FK-eABF` | `prod_run.mdp` | `../system/step6.6_equilibration.gro` | `../system/topol.top`, plus `-n ../system/index.ndx` |

NAMD, from a method folder:

```bash
cd ibuprofen_hydration/FK-elambdaABF && namd3 +p8 +devices 0 fk-elabf-rep1.conf
cd chignolin/FK-eABF && namd3 +p8 +devices 0 fix.namd
```

## Units

PLUMED inputs use kJ/mol, nm and rad unless they set `UNITS` (the argon and Leu<sub>5</sub> inputs use
Å). Colvars inputs use NAMD's units: kcal/mol, Å and degrees.
