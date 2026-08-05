# Smart Sorting - Sorting Algorithms Comparison

A Streamlit-based interactive web application that visualizes and compares various sorting algorithms. This tool allows users to select different sorting algorithms, input custom lists of numbers, and observe their performance both individually and comparatively.

## 🌟 Features

- **Interactive UI**: Clean and user-friendly interface built with Streamlit
- **Multiple Algorithms**: Compare 6 different sorting algorithms
- **Real-time Execution**: See sorted results instantly with execution time
- **Performance Comparison**: Visual comparison chart showing execution times for all algorithms
- **Custom Input**: Enter your own list of numbers or use randomly generated data
- **Algorithm Descriptions**: Learn about each algorithm's approach and complexity

## 🔧 Sorting Algorithms Included

1. **Bubble Sort** (O(n²))
   - Simplest algorithm: repeatedly compares and swaps adjacent elements

2. **Insertion Sort** (O(n²))
   - Like manual sorting: inserts each number in its proper position
   - Efficient for small lists

3. **Merge Sort** (O(n log n))
   - Divide and conquer approach
   - Splits list in half, sorts recursively, then merges

4. **Selection Sort** (O(n²))
   - Finds the smallest element in each iteration
   - Simple but slow for large datasets

5. **Quick Sort** (O(n log n))
   - Uses pivot-based partitioning
   - Very fast in practice

6. **Heap Sort** (O(n log n))
   - Works with heap tree structure
   - Consistent performance but unstable

## 📋 Requirements

- Python 3.7+
- Streamlit
- Matplotlib

## 🚀 Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd <repository-directory>
```

2. Install dependencies:
```bash
pip install streamlit matplotlib
```

## 🎯 Usage

Run the application using Streamlit:

```bash
streamlit run app.py
```

The application will open in your default web browser at `http://localhost:8501`.

### How to Use

1. **Select an Algorithm**: Choose from the dropdown menu
2. **Enter Numbers**: Input a space-separated list of integers
3. **Sort**: Click the "Sort" button to see the result
4. **View Results**: See the sorted list and execution time
5. **Compare Performance**:
   - Adjust the slider to set the number of random elements
   - Click "Plot Comparison Chart" to visualize all algorithms' performance

## 📁 Project Structure

```
/workspace/
├── app.py              # Main Streamlit application
├── bubble_sort.py      # Bubble Sort implementation
├── insertion_sort.py   # Insertion Sort implementation
├── merge.py            # Merge Sort implementation
├── selection_sort.py   # Selection Sort implementation
└── README.md           # This file
```

## 🎨 Application Sections

### Individual Algorithm Testing
- Select any sorting algorithm from the dropdown
- Read the description and time complexity
- Enter custom numbers or use the default example
- View sorted output and execution time in seconds

### Comparative Analysis
- Interactive slider to adjust dataset size (10-2000 elements)
- Horizontal bar chart comparing execution times
- Visual representation of algorithm efficiency

## ⚙️ Technical Details

- **Frontend**: Streamlit web framework
- **Visualization**: Matplotlib for performance charts
- **Algorithm Complexity**:
  - O(n²) algorithms: Bubble Sort, Insertion Sort, Selection Sort
  - O(n log n) algorithms: Merge Sort, Quick Sort, Heap Sort

## 📝 Example

Input: `5 2 8 3 1`

Output after sorting: `[1, 2, 3, 5, 8]`

Execution time varies by algorithm and input size.

## 🤝 Contributing

Feel free to fork this project and submit pull requests for:
- Additional sorting algorithms
- Improved visualizations
- Bug fixes
- Enhanced documentation

## 📄 License

This project is open source and available for educational purposes.

## 🙏 Acknowledgments

- Built with [Streamlit](https://streamlit.io/)
- Visualization powered by [Matplotlib](https://matplotlib.org/)

---

**Happy Sorting! 🚀**
