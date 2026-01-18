# 💰 Expense Tracker

A simple and intuitive web-based expense tracking application to manage your monthly finances effectively.

## 🌟 Features

- **Monthly Expense Tracking** - Track all your expenses by month
- **Income Management** - Set and manage your monthly income
- **Category-Based Organization** - Organize expenses into categories:
  - Food
  - Transport
  - Shopping
  - Bills
  - Entertainment
  - Healthcare
  - Education
  - Other

- **Real-Time Summary** - View your:
  - Total Income
  - Total Expenses
  - Remaining Balance

- **Category Breakdown** - Visual breakdown of spending by category with percentages
- **Expense Filtering** - Filter expenses by category
- **Data Persistence** - All data is automatically saved in your browser's local storage
- **Responsive Design** - Works on desktop, tablet, and mobile devices
- **Accessible UI** - Built with accessibility best practices

## 🚀 Live Demo

Visit the live application: [Expense Tracker on Vercel](https://expense-tracker-xyz.vercel.app)

## 📋 Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
- **Storage:** Browser LocalStorage
- **Deployment:** Vercel

## 📁 Project Structure

```
├── index.html          # Main HTML structure
├── Style.css           # Styling and responsive design
├── Script.js           # Core application logic
└── README.md           # This file
```

## 🎯 How to Use

1. **Set Your Monthly Income**
   - Enter your monthly income in the input field
   - Select the month you want to track

2. **Add Expenses**
   - Fill in the expense description
   - Enter the amount
   - Select a category
   - Choose the date
   - Click "Add Expense"

3. **View Summary**
   - See your total income, expenses, and balance at the top
   - View category-wise breakdown in the left panel

4. **Manage Expenses**
   - Filter expenses by category using the dropdown
   - Delete expenses by clicking the "Delete" button
   - All changes are automatically saved

## 💾 Data Storage

All your expense data is stored securely in your browser's local storage. No data is sent to any server. Your financial information stays with you!

## 🔧 Installation & Development

### Clone the Repository
```bash
git clone https://github.com/Abhi23raj472/expense-tracker.git
cd expense-tracker
```

### Open Locally
Simply open `index.html` in your web browser, or use a local server:
```bash
# Using Python
python -m http.server 8000

# Using Node.js (with http-server)
npx http-server
```

Visit `http://localhost:8000` in your browser.

## 📱 Browser Compatibility

- Chrome/Edge (Latest)
- Firefox (Latest)
- Safari (Latest)
- Mobile Browsers

## 🛠️ Customization

### Add New Categories
Edit the category options in `index.html` (around line 69):
```html
<select id="category">
    <option value="Your-Category">Your Category</option>
</select>
```

Also update the `categoryColors` object in `Script.js`:
```javascript
const categoryColors = {
    'Your-Category': 'cat-your-category'
};
```

### Customize Currency
Search for `₹` in the files and replace with your currency symbol.

## 📊 Features in Development

- [ ] Export data as CSV/PDF
- [ ] Budget setting and alerts
- [ ] Monthly comparison charts
- [ ] Cloud backup
- [ ] Multi-user support

## 🤝 Contributing

Feel free to fork this project and submit pull requests for any improvements!

## 📄 License

This project is open source and available under the MIT License.

## 💬 Support

If you have any questions or issues, please create an issue in the repository.

---

**Made with ❤️ by Abhi23raj472**

Stay on budget, stay financially healthy! 💪
