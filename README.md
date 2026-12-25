# regfe

High-dimensional fixed effects in Stata with a native Rust engine. The package includes linear regression, instrumental variables, binary logit, Poisson pseudo-maximum likelihood, negative binomial regression and prediction. No Rust toolchain or other community-contributed Stata package is needed to fit these models.

**Author** — Weiwei Zheng, Institute of Economics, Shanghai Academy of Social Sciences, Shanghai 200020, China. [Author website](https://weiweizheng.eu.org/)

## Installation

Version 2.2.1 uses full variable names in the NLSWORK examples and retains the macOS and Linux plugin lookup fix. Restart Stata after updating. Run `which regfe_load, all` to check that version 2.2.1 is first on the ado-path.

Use Stata 16 or later. Close any Stata session that has loaded an older plugin before upgrading. Run **one** of the following commands in a fresh session after the distribution files are published.

### Author website

```stata
net install regfe, replace from("https://weiweizheng.eu.org/uploads/regfe/")
```

### GitHub

```stata
net install regfe, replace from("https://raw.githubusercontent.com/WeiweiZheng1997/regfe/main/")
```

Stata reads `stata.toc` and `regfe.pkg` directly. The [GitHub repository page](https://github.com/WeiweiZheng1997/regfe/) serves HTML, so use the raw address above. Both methods install the entire family.

### Offline

Extract the distribution ZIP or the GitHub source ZIP. In Stata, change to the extracted directory containing `stata.toc` and `regfe.pkg`, then run

```stata
net install regfe, replace from("`c(pwd)'")
```

### SSC

Once Boston College lists the package, `ssc describe regfe` will return its catalog entry. Only then use

```stata
ssc install regfe, replace
```

## Platform support

All five native libraries ship in the same package. `regfe_load` selects the library at runtime using the operating system and machine type reported by Stata. Use the binary matching the architecture of the Stata process.

| Platform | Architecture | File |
|---|---|---|
| Windows | x86-64 | `regfe_windows.plugin` |
| Linux with glibc | x86-64 | `regfe_linux_x86_64.plugin` |
| Linux with glibc | AArch64 | `regfe_linux_aarch64.plugin` |
| macOS | Intel | `regfe_macos_x86_64.plugin` |
| macOS | Apple silicon | `regfe_macos_arm64.plugin` |

Windows is tested with Stata/MP 19.5. Linux and macOS binaries were cross-compiled with glibc 2.17 and macOS 11 deployment targets, respectively. Native execution on these platforms remains unverified. A compatible Stata build is required. No 32-bit or Windows ARM64 binary is included.

## Verify the installation

Run the example in a fresh session. `sysuse auto, clear` replaces the data in memory.

```stata
which regfe
which regfeiv
regfe_load
return list
sysuse auto, clear
regfe price weight length, absorb(rep78) timeit
predict double index, xb
help regfe
help regfeiv
```

If Stata finds a different installation, inspect `which regfe, all` and `adopath`. If the plugin cannot load, check `display c(os)` and `display c(machine_type)` against the table and check that the downloaded library is a binary file. On macOS follow the operating system's approval process for trusted downloaded software.

## Commands

| Command | Version | Purpose |
|---|---|---|
| `regfe` | 2.2.1 | OLS and weighted least squares with adaptive absorption |
| `regfeiv` | 2.2.1 | 2SLS by default, LIML, two-step GMM and control functions |
| `regfelogit` | 2.2.1 | Binary logit with absorbed effects |
| `regfeppml` | 2.2.1 | PPML with absorbed effects |
| `regfenbreg` | 2.2.1 | Unconditional fixed-effects NB2 |
| `regfe_p` | 2.2.1 | Shared prediction routine called by `predict` |
| `regfe_load` | 2.2.1 | Native library locator |

Each estimator can be called directly. `absorb()` specifies group effects and `cluster()` specifies the dependence structure. The following synthetic example uses the same two effects across all five models.

```stata
clear
set seed 621923
set obs 2400
generate int id = ceil(_n/60)
generate int t = mod(_n,6)
generate double x = rnormal()
generate double z = rnormal()
generate double v = rnormal()
generate double d = z + .4*x + v
generate double a = .2*sin(id) + .1*t
generate double y = .5*d - .2*x + a + .5*v + rnormal()
generate byte b = runiform() < invlogit(.3*x + a)
generate long n = rpoisson(exp(.2*x + a)*rgamma(2,.5))
regfe y x d, absorb(id t) cluster(id)
regfeiv y x (d = z), absorb(id t) cluster(id) first table
regfelogit b x, absorb(id t) cluster(id)
predict double probability, pr
regfeppml n x, absorb(id t) cluster(id)
predict double mean, mu
regfenbreg n x, absorb(id t) cluster(id)
```

`first` displays individual first stages. `table` also prints first-stage and structural estimates side by side. Use `ivregress` as an option for official 2SLS sample and large-sample inference conventions. Predictions exclude absorbed group contributions. Use `help regfe_p` for details.

`help regfe_examples` contains the separate timing experiment. Comparison packages are needed only for the benchmark commands that use them. Third-party library notices are in [regfe_notices.sthlp](regfe_notices.sthlp).

## Distribution

Keep the package files together, preserve case and transfer `.plugin` files in binary mode. `SHA256SUMS` lists the release checksums. To remove the installed package, run `ado uninstall regfe` from a fresh Stata session.
