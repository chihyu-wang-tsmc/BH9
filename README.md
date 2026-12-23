# BH9 反應能障資料集

449 個有機反應的能障與反應能，附反應物、過渡態、產物的結構。參考能量用 DLPNO-CCSD(T)/CBS 計算，適合拿來檢驗 DFT 或機器學習模型算得準不準。

這裡放的是 figshare 上的完整檔案，內容沒有改過。**`BH9_SI/` 是 2022 年更正版，請用這一份**；2021 年原版只留在 `original/` 備查。

## 內容

| 路徑 | 說明 |
|---|---|
| `BH9_SI/Reference.org` | 總表：每個反應的類型、正向能障、逆向能障、反應能 |
| `BH9_SI/XYZ_files/` | 1,775 個結構。`01_1R`、`01_1TS`、`01_1P` 是反應物、過渡態、產物；同一側有多個分子時寫成 `R1`、`R2`、`P1`、`P2`，依此類推 |
| `BH9_SI/DB_files/BH/` | 898 個能障檔，正向（`forward`）和逆向（`reverse`）各 449 個 |
| `BH9_SI/DB_files/RE/` | 449 個反應能檔 |
| `BH9_SI-correction.pdf` | 更正版的反應圖與能量表 |
| `original/ct2c00362_si_001.zip` | 2022 年更正版原始壓縮檔，上面各項就是從這裡解開的 |
| `original/ct1c00694_si_001.zip` | 2021 年原版，**部分能量有誤** |
| `original/ct1c00694_si_002.pdf` | 計算細節（2021 年） |

能量單位是 kcal/mol（除以 23.06 換算成 eV），座標單位是 Å。

## 檔案格式

**`.xyz`**：第一行是原子數，第二行是「電荷 自旋多重度」，之後每行是元素和座標。

**`.db`**：一個檔案就是一道算式。`ref` 是參考值；每個 `molc` 區塊是一個分子，後面三個數字是係數、電荷、自旋多重度。把每個分子的能量乘上係數加總，再和 `ref` 比較。

```python
def read_db(path):
    ref, mols = None, []
    for line in open(path):
        s = line.split()
        if not s or s[0] == "end":
            continue
        if s[0] == "ref":
            ref = float(s[1])
        elif s[0] == "molc":
            mols.append({"coef": float(s[1]), "charge": int(s[2]), "mult": int(s[3]), "atoms": []})
        else:
            mols[-1]["atoms"].append((s[0], *map(float, s[1:4])))
    return ref, mols

ref, mols = read_db("BH9_SI/DB_files/BH/BH9-BH_364_forward.db")
print(ref, [(m["coef"], len(m["atoms"])) for m in mols])
# 15.72 [(1.0, 17), (-1.0, 14), (-1.0, 3)]
# 一個過渡態（17 個原子）減去兩個反應物（14 和 3 個原子）
```

總表的 `id` 對應 `.db` 檔名（`BH9-BH_364_forward.db`），`System` 對應 `.xyz` 檔名（`06_1TS.xyz`）。

## 反應類型

| 類型 | 反應 | 數量 |
|---|---|---|
| I | 自由基重排與加成 | 48 |
| II | 周環反應 | 140 |
| III | 鹵素原子轉移 | 43 |
| IV | 氫原子轉移 | 90 |
| V | 氫負離子轉移 | 42 |
| VI | 含硼、含矽反應 | 35 |
| VII | 質子轉移 | 10 |
| VIII | 親核取代 | 15 |
| IX | 親核加成 | 26 |

過渡態有 11 到 71 個原子，元素包含 H、C、N、O、F、B、Si、P、S、Cl。

**含矽的有 35 個**，過渡態 17 到 63 個原子，`id` 是：32、82–85、140、141、358、364–367、369–372、378、381–398。

## 使用時要注意

- **更正版改了 14 個反應的能量**，`id` 是 41、45、47、197、204、207、263–265、271、306、311、317、319，都不含矽。有些差很多，例如 197 的正向能障從 −67.71 改成 9.16。結構沒有改。
- **能障從分開的分子算起，所以會有負值**，共 26 個反應。最大的是 339 的逆向（−96.26）和 406 的雙向（−31.63、−30.51），反應的分子帶電，靠近時就先放出大量能量。
- **過渡態確認過只有一個虛頻**，也看過振動方向是否沿著反應進行；計算細節沒有提到做 IRC。最後的結構用 CAM-B3LYP-D3(BJ)/6-311++G\*\* 最佳化。

## 檢查結果

總表、`.db`、`.xyz` 三處互相核對過：能量一致，正向減逆向等於反應能（容許四捨五入），每道算式兩邊的原子數相等，座標相同。

`original/` 的三個檔案和 figshare 公布的 MD5 相同。要檢查下載是否完整：

```bash
sha256sum --quiet -c SHA256SUMS && echo ok
```

## 來源與授權

資料由 Viki Kumar Prasad、Zhipeng Pei、Simon Edelmann、Alberto Otero-de-la-Roza、Gino A. DiLabio 製作，以 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) 授權：要註明出處，**限非商業用途**。全文見 `LICENSE`。本 repo 只解開壓縮檔並加上這份說明。

使用時請引用：

- BH9, a New Comprehensive Benchmark Data Set for Barrier Heights and Reaction Energies: Assessment of Density Functional Approximations and Basis Set Incompleteness Potentials. *J. Chem. Theory Comput.* 2022, 18, 151–166. <https://doi.org/10.1021/acs.jctc.1c00694>
- 更正：<https://doi.org/10.1021/acs.jctc.2c00362>

原始檔案：[更正版](https://doi.org/10.1021/acs.jctc.2c00362.s001)、[2021 年原版](https://doi.org/10.1021/acs.jctc.1c00694.s001)、[計算細節](https://doi.org/10.1021/acs.jctc.1c00694.s002)
