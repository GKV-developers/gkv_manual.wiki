# 第8回GKV講習会 資料

## 配布資料
- [GKV_training_20250804_v05.pdf](https://github.com/user-attachments/files/21541823/GKV_training_20250804_v05.pdf)
- [GKV_Python_20250804_v04.pdf](https://github.com/user-attachments/files/21541825/GKV_Python_20250804_v04.pdf)

以下では、ハンズオン実習に際しPDFではコマンドやスクリプトのコピー＆ペーストに難があったため、該当部分を抜き出したMarkdownを示す。
## 第1部 GKVハンズオントレーニング（Markdown版） 
![GKV_training_20250804_v05_p01.png](handson8th_images/GKV_training_20250804_v05_p01.png)
***
![GKV_training_20250804_v05_p02.png](handson8th_images/GKV_training_20250804_v05_p02.png)
***
![GKV_training_20250804_v05_p03.png](handson8th_images/GKV_training_20250804_v05_p03.png)
***
![GKV_training_20250804_v05_p04.png](handson8th_images/GKV_training_20250804_v05_p04.png)
***
![GKV_training_20250804_v05_p05.png](handson8th_images/GKV_training_20250804_v05_p05.png)
***
![GKV_training_20250804_v05_p06.png](handson8th_images/GKV_training_20250804_v05_p06.png)
***
![GKV_training_20250804_v05_p07.png](handson8th_images/GKV_training_20250804_v05_p07.png)
🖥️bashコマンド
```bash
mkdir ~/myvenv/                     # ~/myvenv/にvenv仮想環境をまとめて入れておくことにする。
python3.12 -m venv ~/myvenv/env01   # プリインストールされているPython3.12をベースに仮想環境名env01を作成
source ~/myvenv/env01/bin/activate  # env01を有効化
```
🖥️bashコマンド
```bash
python -m pip install --upgrade pip # 最初にパッケージマネージャ pip 自身のアップグレード

pip install jupyterlab xarray dask zarr f90nml numba pyevtk pyvista pydmd # diag_python用
pip install bzx         # BZX
pip install gkvfig      # gkvfig
```
***
![GKV_training_20250804_v05_p08.png](handson8th_images/GKV_training_20250804_v05_p08.png)
🖥️bashコマンド
```bash
wget https://github.com/GKV-developers/gkvp/archive/refs/tags/f0.65.tar.gz -O gkvp-f0.65.tar.gz
```
🖥️bashコマンド
```bash
tar xzvf gkvp-f0.65.tar.gz
```
🖥️bashコマンド
```bash
module load intel/2025.1
```
***
![GKV_training_20250804_v05_p09.png](handson8th_images/GKV_training_20250804_v05_p09.png)
***
![GKV_training_20250804_v05_p10.png](handson8th_images/GKV_training_20250804_v05_p10.png)
***
![GKV_training_20250804_v05_p11.png](handson8th_images/GKV_training_20250804_v05_p11.png)
***
![GKV_training_20250804_v05_p12.png](handson8th_images/GKV_training_20250804_v05_p12.png)
***
![GKV_training_20250804_v05_p13.png](handson8th_images/GKV_training_20250804_v05_p13.png)
***
![GKV_training_20250804_v05_p14.png](handson8th_images/GKV_training_20250804_v05_p14.png)
***
![GKV_training_20250804_v05_p15.png](handson8th_images/GKV_training_20250804_v05_p15.png)
***
![GKV_training_20250804_v05_p16.png](handson8th_images/GKV_training_20250804_v05_p16.png)
***
![GKV_training_20250804_v05_p17.png](handson8th_images/GKV_training_20250804_v05_p17.png)
***
![GKV_training_20250804_v05_p18.png](handson8th_images/GKV_training_20250804_v05_p18.png)
***
![GKV_training_20250804_v05_p19.png](handson8th_images/GKV_training_20250804_v05_p19.png)
***
![GKV_training_20250804_v05_p20.png](handson8th_images/GKV_training_20250804_v05_p20.png)
🖥️bashコマンド
```bash
cd gkvp-f0.65/run/
make clean   		# ←省略可能
make			# module load intelが済んでいるか確認
```
🖥️bashコマンド
```bash
./shoot 1 1
```
***
![GKV_training_20250804_v05_p21.png](handson8th_images/GKV_training_20250804_v05_p21.png)
🖥️bashコマンド
```bash
cd /data/(ユーザーID)/gkv_training/linear_test/
```
***
![GKV_training_20250804_v05_p22.png](handson8th_images/GKV_training_20250804_v05_p22.png)
***
![GKV_training_20250804_v05_p23.png](handson8th_images/GKV_training_20250804_v05_p23.png)
📝Pythonスクリプト
```Python
#!/usr/bin/env python3
import numpy as np
import matplotlib.pyplot as plt
data = np.loadtxt("./hst/gkvp.eng.001")
t = data[:,0]
eng_total = data[:,1]
plt.plot(t,eng_total,"+-")
plt.show()
```
📝Pythonスクリプト
```Python
#!/usr/bin/env python3
import numpy as np
import matplotlib.pyplot as plt
data = np.loadtxt("./hst/gkvp.dsp.001")
ky = data[:,1]
gamma = data[:,3]
plt.plot(ky,gamma,"+-")
plt.show()
```
***
![GKV_training_20250804_v05_p24.png](handson8th_images/GKV_training_20250804_v05_p24.png)
📝Pythonスクリプト
```Python
#!/usr/bin/env python3
import xarray as xr
import matplotlib.pyplot as plt
ds = xr.open_mfdataset("./phi/gkvp.phi.*.zarr", consolidated=False)
zz = ds.zz[:]
phi = ds.sel(ky=0.25, method="nearest").phi[-1,:,0]
plt.plot(zz,phi.real,"+-")
plt.plot(zz,phi.imag,".-")
plt.show()
```
***
![GKV_training_20250804_v05_p25.png](handson8th_images/GKV_training_20250804_v05_p25.png)
🖥️bashコマンド
```bash
python -m gkvfig -d /data/(ユーザーID)/gkv_training/linear_test/ 
```
🖥️bashコマンド
```bash
cd /data/(ユーザーID)/gkv_training/linear_test/　# 出力ディレクトリに移動 
python -m gkvfig -d ./
```
***
![GKV_training_20250804_v05_p26.png](handson8th_images/GKV_training_20250804_v05_p26.png)
🖥️bashコマンド
```bash
cd figpdf_年月日_時分秒/
evince fig_stdout.pdf
```
***
![GKV_training_20250804_v05_p27.png](handson8th_images/GKV_training_20250804_v05_p27.png)
🖥️bashコマンド
```bash
cd /data/(ユーザーID)/gkv_training/linear_test/
wget https://github.com/GKV-developers/diag_python/archive/refs/tags/f0.65_01.tar.gz -O diag_python-f0.65_01.tar.gz
tar xzvf diag_python-f0.65_01.tar.gz
```
***
![GKV_training_20250804_v05_p28.png](handson8th_images/GKV_training_20250804_v05_p28.png)
🖥️bashコマンド（Open OnDemandのJupyterから開いたTerminal上で）
```bash
source ~/myvenv/env01/bin/activate      # 既にenv01が有効化されている場合は省略可能
python -m ipykernel install --user --name=env01
```
🖥️bashコマンド（Open OnDemandのJupyterから開いたTerminal上で）
```bash
ln -s /data/(ユーザーID)/ ~/data
```
***
![GKV_training_20250804_v05_p29.png](handson8th_images/GKV_training_20250804_v05_p29.png)
***
![GKV_training_20250804_v05_p30.png](handson8th_images/GKV_training_20250804_v05_p30.png)
***
![GKV_training_20250804_v05_p31.png](handson8th_images/GKV_training_20250804_v05_p31.png)
***
![GKV_training_20250804_v05_p32.png](handson8th_images/GKV_training_20250804_v05_p32.png)
***
![GKV_training_20250804_v05_p33.png](handson8th_images/GKV_training_20250804_v05_p33.png)
***
![GKV_training_20250804_v05_p34.png](handson8th_images/GKV_training_20250804_v05_p34.png)
***
![GKV_training_20250804_v05_p35.png](handson8th_images/GKV_training_20250804_v05_p35.png)
***



## 第2部 ポスト処理・可視化向けPython体験実習（Markdown版） 
![GKV_Python_20250804_v04_p01.png](handson8th_images/GKV_Python_20250804_v04_p01.png)
***
![GKV_Python_20250804_v04_p02.png](handson8th_images/GKV_Python_20250804_v04_p02.png)
***
![GKV_Python_20250804_v04_p03.png](handson8th_images/GKV_Python_20250804_v04_p03.png)
***
![GKV_Python_20250804_v04_p04.png](handson8th_images/GKV_Python_20250804_v04_p04.png)
🖥️bashコマンド
```bash
mkdir ~/myvenv/                     # ここでは~/myvenv/にvenv仮想環境をまとめる
python3.12 -m venv ~/myvenv/env01   # Python3.12をベースに仮想環境名env01を作成
```
🖥️bashコマンド
```bash
source ~/myvenv/env01/bin/activate  # env01を有効化
```
🖥️bashコマンド
```bash
pip install --upgrade pip	    # pip 自身のアップグレードを例に
```
🖥️bashコマンド
```bash
pip install jupyterlab xarray zarr numpy scipy matplotlib # 今回使う物
```
***
![GKV_Python_20250804_v04_p05.png](handson8th_images/GKV_Python_20250804_v04_p05.png)
***
![GKV_Python_20250804_v04_p06.png](handson8th_images/GKV_Python_20250804_v04_p06.png)
🖥️bashコマンド（Open OnDemandのJupyterから開いたTerminal上で）
```bash
source ~/myvenv/env01/bin/activate      # 既にenv01が有効化されている場合は省略可能
python -m ipykernel install --user --name=env01
```
🖥️bashコマンド（Open OnDemandのJupyterから開いたTerminal上で）
```bash
ln -s /data/(ユーザーID)/ ~/data
```
***
![GKV_Python_20250804_v04_p07.png](handson8th_images/GKV_Python_20250804_v04_p07.png)
***
![GKV_Python_20250804_v04_p08.png](handson8th_images/GKV_Python_20250804_v04_p08.png)
***
![GKV_Python_20250804_v04_p09.png](handson8th_images/GKV_Python_20250804_v04_p09.png)
***
![GKV_Python_20250804_v04_p10.png](handson8th_images/GKV_Python_20250804_v04_p10.png)
📝Pythonスクリプト
```Python
import numpy as np
import matplotlib.pyplot as plt
data = np.loadtxt("../linear_test/hst/gkvp.dsp.001")
kx = data[:,0]
ky = data[:,1]
omega = data[:,2]
gamma = data[:,3]
fig = plt.figure(figsize=(4,3),dpi=150)
ax = fig.add_subplot()
ax.axhline(0,lw=0.5,c="black")
ax.plot(ky,gamma,".-",label=r"$\gamma$")
ax.plot(ky,omega/4,"+--",label=r"$\omega_r/4$")
ax.legend(bbox_to_anchor=(0,0),loc="lower left")
ax.set_xlim(0,None)
ax.set_ylim(None,0.3)
ax.set_xlabel(r"Poloidal wavenumber $k_y$")
ax.set_ylabel(r"Frequency $\omega_r$, growth rate $\gamma$")
fig.tight_layout()
plt.show()
```
***
![GKV_Python_20250804_v04_p11.png](handson8th_images/GKV_Python_20250804_v04_p11.png)
***
![GKV_Python_20250804_v04_p12.png](handson8th_images/GKV_Python_20250804_v04_p12.png)
***
![GKV_Python_20250804_v04_p13.png](handson8th_images/GKV_Python_20250804_v04_p13.png)
📝Pythonスクリプト
```Python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.colors as colors
data = np.loadtxt("../linear_test/hst/gkvp.eng.001")
t = data[:,0]
eng_total = data[:,1]
eng_ky = data[:,2:]
global_ny = eng_ky.shape[1] - 1
kymin = 0.05
ky = kymin * np.arange(global_ny+1)
fig = plt.figure(figsize=(4,3),dpi=150)
ax = fig.add_subplot()
# mesh = ax.pcolormesh(ky,t,eng_ky)
mesh = ax.pcolormesh(ky,t,eng_ky,norm=colors.LogNorm(vmin=1e-4, vmax=1))
ax.set_xlim(ky[0],ky[-1])
ax.set_ylim(t[0],t[-1])
ax.set_xlabel(r"Poloidal wavenumber $k_y$")
ax.set_ylabel(r"Time $t$")
fig.colorbar(mesh,label=r"$\sum_{k_x} \langle |\phi_\boldsymbol{k}|^2 \rangle$")
fig.tight_layout()
plt.show()
```
***
![GKV_Python_20250804_v04_p14.png](handson8th_images/GKV_Python_20250804_v04_p14.png)
***
![GKV_Python_20250804_v04_p15.png](handson8th_images/GKV_Python_20250804_v04_p15.png)
📝Pythonスクリプト
```Python
import numpy as np
import xarray as xr
import matplotlib.pyplot as plt
ds = xr.open_mfdataset("../linear_test/phi/gkvp.phi.001.zarr/")
t = (ds.t).to_numpy(); zz = (ds.zz).to_numpy()
mx=0; my=4; iz=len(zz)//2
phi = (ds.phi[:,:,my,mx]).to_numpy()
phi_normalized = phi[:,:] / phi[:,iz:iz+1]
fig = plt.figure(figsize=(6,2.5))
ax = fig.add_subplot()
for it in range(0,len(t),10):
    ax.clear()
    ax.axhline(0,lw=0.5,c="black")
    ax.plot(zz,phi_normalized[it,:].real,'.-',label=r"Re[$\phi_\boldsymbol{k}$]")
    ax.plot(zz,phi_normalized[it,:].imag,'+--',label=r"Im[$\phi_\boldsymbol{k}$]")
    ax.set_title(r"Electrostatic potential at t={:4.2f}".format(t[it]))
    ax.set_xlabel(r"Field-aligned coordinate $z$")
    ax.set_ylabel(r"$\phi_\boldsymbol{k}(z) / \phi_\boldsymbol{k}(0)$")
    ax.set_xlim(zz[0],zz[-1])
    ax.set_ylim(-0.5,1.5)
    ax.set_xticks(np.linspace(-3*np.pi,3*np.pi,7))
    ax.set_xticklabels([r"$-3\pi$",r"$-2\pi$",r"$-\pi$",0,r"$\pi$",r"$2\pi$",r"$3\pi$"])
    ax.legend(bbox_to_anchor=(1,1),loc="upper right")
    filename="./png/animation_t{:08d}.png".format(it)
    fig.savefig(filename,dpi=150)
fig.clear()
plt.close(fig)
```
***
![GKV_Python_20250804_v04_p16.png](handson8th_images/GKV_Python_20250804_v04_p16.png)
***
![GKV_Python_20250804_v04_p17.png](handson8th_images/GKV_Python_20250804_v04_p17.png)
***
![GKV_Python_20250804_v04_p18.png](handson8th_images/GKV_Python_20250804_v04_p18.png)
📝Pythonスクリプト
```Python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.colors as colors
data = np.loadtxt("../linear_test/hst/gkvp.eng.001")
t = data[:,0]
eng_total = data[:,1]
eng_ky = data[:,2:]
global_ny = eng_ky.shape[1] - 1
kymin = 0.05
ky = kymin * np.arange(global_ny+1)
#--- データの読み込みまではEx. 2と同様 ---#

tsta=15.0    # ここから、
tend=20.0    # ここまで時間平均
it_sta=np.abs(t[:]-tsta).argmin() # t[:]-tstaが最小となるインデックスを取得
it_end=np.abs(t[:]-tend).argmin() 
ave_eng_ky = np.average(eng_ky[it_sta:it_end,:], axis=0) # 時間軸axis=0上で平均
fig = plt.figure(figsize=(4,3),dpi=150)
ax = fig.add_subplot()
ax.plot(ky,ave_eng_ky,".-")
ax.set_title(r"Time averaged {:4.2f}$\leq t<${:4.2f}".format(t[it_sta],t[it_end]))
ax.set_xlim(ky[0],ky[-1])
ax.set_xlabel(r"Poloidal wavenumber $k_y$")
ax.set_ylabel(r"$\sum_{k_x} \langle |\phi_\boldsymbol{k}|^2 \rangle$")
fig.tight_layout()
plt.show()
```
***
![GKV_Python_20250804_v04_p19.png](handson8th_images/GKV_Python_20250804_v04_p19.png)
📝Pythonスクリプト
```Python
import numpy as np
import scipy as sp
import xarray as xr
import matplotlib.pyplot as plt
ds = xr.open_mfdataset("../linear_test/phi/gkvp.phi.001.zarr/")
t = (ds.t).to_numpy()
phi = (ds.phi[:,48,4,0]).to_numpy()

def fit_func(param, t):
    ampl, phase, omega_r, gamma = param
    phi0 = ampl * np.exp(1j * phase)
    return phi0 * np.exp(-1j * omega_r * t) * np.exp(gamma * t)
def loss(param, t, phi):
    return np.abs(phi - fit_func(param, t))
param = [0.1, 0, -0.4, 0.1]  # Initial guess 
optimize_result = sp.optimize.least_squares(loss, param, args=(t[150:]-t[150],phi[150:]))
param = optimize_result.x
print("Real frequency:", param[2], “, Growth rate:", param[3])
fig = plt.figure(figsize=(6,2.5))
ax = fig.add_subplot()
ax.plot(t,phi.real,'+',label=r"Re[$\phi_\boldsymbol{k}$]")
ax.plot(t,phi.imag,'x',label=r"Im[$\phi_\boldsymbol{k}$]")
ax.plot(t,fit_func(param,t-t[150]).real,label="fit")
ax.plot(t,fit_func(param,t-t[150]).imag,label="fit")
ax.legend()
plt.show()
```
***
![GKV_Python_20250804_v04_p20.png](handson8th_images/GKV_Python_20250804_v04_p20.png)
***
![GKV_Python_20250804_v04_p21.png](handson8th_images/GKV_Python_20250804_v04_p21.png)
***
![GKV_Python_20250804_v04_p22.png](handson8th_images/GKV_Python_20250804_v04_p22.png)
***
![GKV_Python_20250804_v04_p23.png](handson8th_images/GKV_Python_20250804_v04_p23.png)
***
![GKV_Python_20250804_v04_p24.png](handson8th_images/GKV_Python_20250804_v04_p24.png)
***
![GKV_Python_20250804_v04_p25.png](handson8th_images/GKV_Python_20250804_v04_p25.png)
***
![GKV_Python_20250804_v04_p26.png](handson8th_images/GKV_Python_20250804_v04_p26.png)
***
![GKV_Python_20250804_v04_p27.png](handson8th_images/GKV_Python_20250804_v04_p27.png)
***
![GKV_Python_20250804_v04_p28.png](handson8th_images/GKV_Python_20250804_v04_p28.png)
***
![GKV_Python_20250804_v04_p29.png](handson8th_images/GKV_Python_20250804_v04_p29.png)
***
![GKV_Python_20250804_v04_p30.png](handson8th_images/GKV_Python_20250804_v04_p30.png)
***
![GKV_Python_20250804_v04_p31.png](handson8th_images/GKV_Python_20250804_v04_p31.png)
***
![GKV_Python_20250804_v04_p32.png](handson8th_images/GKV_Python_20250804_v04_p32.png)
***
![GKV_Python_20250804_v04_p33.png](handson8th_images/GKV_Python_20250804_v04_p33.png)
***
![GKV_Python_20250804_v04_p34.png](handson8th_images/GKV_Python_20250804_v04_p34.png)
***
![GKV_Python_20250804_v04_p35.png](handson8th_images/GKV_Python_20250804_v04_p35.png)
***
![GKV_Python_20250804_v04_p36.png](handson8th_images/GKV_Python_20250804_v04_p36.png)
***
![GKV_Python_20250804_v04_p37.png](handson8th_images/GKV_Python_20250804_v04_p37.png)
***
![GKV_Python_20250804_v04_p38.png](handson8th_images/GKV_Python_20250804_v04_p38.png)
***
![GKV_Python_20250804_v04_p39.png](handson8th_images/GKV_Python_20250804_v04_p39.png)***
