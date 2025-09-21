# Google Script Invoicing Tool

This tool was created for my brother’s invoices—he prefers using **Google Docs** for creating them. While there are plenty of invoicing tools out there, this one is **free** and works directly inside Docs.  

The challenge with Google Docs tables is that you **can’t do math inside the cells**. This script provides a workaround by automatically summing rows and calculating balances.  

---

## 🚀 How It Works
The script runs through the following steps:

1. **Finds the invoice table**  
2. **Selects the rows to total** — everything from the second row (after the header) down to three rows from the bottom  
3. **Adds them up**  
4. **Places the total** in the third row from the bottom (with formatting: dollar sign, cents, styling, etc.)  
5. **Subtracts the “amount paid”** in the second-to-last row  
6. **Outputs the final balance** in the last row  

---

## 📖 Usage

1. Open your invoice in **Google Docs**  
2. Go to:  Extensions > Apps Script
3. Copy and paste the code from this repository into the script editor  
4. Save the project  
5. Reload your Google Doc — you’ll see a **custom menu button** appear  
6. Use that button to run the calculation whenever you update the invoice  

---

## 📝 Notes
- The script is tailored to a specific invoice table layout  
- Google Docs doesn’t allow scripts to run automatically on cell changes  
- To work around this, the script adds a **custom toolbar button** on document open so you can trigger the calculation manually

<img width="1687" height="892" alt="Screenshot 2025-09-21 111848" src="https://github.com/user-attachments/assets/bf480b63-0f92-47bb-ba30-3628749d03ab" />

<img width="1470" height="890" alt="Screenshot 2025-09-21 111929" src="https://github.com/user-attachments/assets/83f5d3c4-a2df-42a2-a737-88300f9f2acc" />
