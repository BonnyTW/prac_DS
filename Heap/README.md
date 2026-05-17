🧠 What is a Heap?

    A heap is a special binary tree stored in an array where:

  It is a complete binary tree (filled left → right)
  It satisfies a heap property
  
  🔢 Array Index Formulas
      For a node at index i: 

    👶 Children
       left  = 2*i + 1
       right = 2*i + 2
    👨 Parent
       parent = (i - 1) // 2
       
🔽 Min Heap vs 🔼 Max Heap

    🔽 Min Heap
        Parent is smaller than children
        parent ≤ left child
        parent ≤ right child
    
      👉 Smallest element is always at the root (index 0)
    
      Example: [2, 5, 4, 7, 9]
  
    🔼 Max Heap
        Parent is greater than children
        parent ≥ left child
        parent ≥ right child
    
    👉 Largest element is always at the root
    
    Example:  [9, 7, 8, 3, 2]
