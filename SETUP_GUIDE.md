# Quick Setup Guide for AI Ethics Assignment

## Step 1: Verify Python Installation

Open PowerShell and check Python version:
```powershell
python --version
```

You should have Python 3.7 or higher. If not, download from: https://www.python.org/downloads/

## Step 2: Create Virtual Environment

Navigate to your assignment folder and create a virtual environment:
```powershell
cd "c:\Users\OnePower\PLP_ASSIGNMENTS\AI Ethics wk-7"
python -m venv venv
```

## Step 3: Activate Virtual Environment

```powershell
.\venv\Scripts\Activate.ps1
```

**Note**: If you get an execution policy error, run:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Then try activating again.

## Step 4: Upgrade pip

```powershell
python -m pip install --upgrade pip
```

## Step 5: Install Required Packages

```powershell
pip install -r requirements.txt
```

This will install:
- pandas, numpy, matplotlib, seaborn, scikit-learn (data science)
- aif360 (AI Fairness 360 toolkit)
- jupyter, notebook (for running notebooks)

**Installation may take 3-5 minutes.**

## Step 6: Launch Jupyter Notebook

```powershell
cd code
jupyter notebook
```

This will open Jupyter in your browser. Click on `COMPAS_Fairness_Audit.ipynb` to open the notebook.

## Step 7: Run the Notebook

In Jupyter:
1. Click "Cell" → "Run All" to execute all cells
2. Or run cells one by one with Shift+Enter

## Troubleshooting

### Issue: "aif360" fails to install

**Solution 1**: Install with conda (if you have Anaconda)
```powershell
conda install -c conda-forge aif360
```

**Solution 2**: Install dependencies separately
```powershell
pip install numpy scipy pandas scikit-learn
pip install aif360
```

### Issue: Jupyter kernel not found

**Solution**: Install ipykernel
```powershell
python -m ipykernel install --user --name=venv
```

Then in Jupyter, select Kernel → Change Kernel → venv

### Issue: Dataset won't download

**Solution**: Download manually
1. Go to: https://github.com/propublica/compas-analysis
2. Download `compas-scores-two-years.csv`
3. Place in the `code` folder
4. Update notebook to load from local file

### Issue: Visualizations not showing

**Solution**: Add this to the first code cell
```python
%matplotlib inline
```

## System Requirements

- **OS**: Windows 10/11, macOS, or Linux
- **Python**: 3.7 or higher (3.8-3.10 recommended)
- **RAM**: 4GB minimum (8GB recommended)
- **Disk Space**: 2GB for packages and data

## Package Versions (Tested)

```
Python 3.9.x or 3.10.x
pandas 1.5.3
numpy 1.24.3
matplotlib 3.7.1
seaborn 0.12.2
scikit-learn 1.2.2
aif360 0.6.1
jupyter 1.0.0
```

## Next Steps

After successful setup:
1. Open `README.md` for full project overview
2. Review `written_answers/AI_Ethics_Assignment.md` for Parts 1, 2, and 4
3. Run `code/COMPAS_Fairness_Audit.ipynb` for Part 3
4. Check `bonus_task/Healthcare_AI_Ethics_Policy.md` for bonus content

## Need Help?

- Check the main `README.md` for detailed troubleshooting
- Post in PLP Academy Community: #AIEthicsAssignment
- Review AI Fairness 360 documentation: https://aif360.readthedocs.io/

---

**Ready to go? Start with the Jupyter notebook and explore AI fairness! 🚀**
