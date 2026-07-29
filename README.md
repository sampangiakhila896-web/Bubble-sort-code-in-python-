def bubble_sort(arr):
    """
    Sorts a list of numbers in ascending order using the Bubble Sort algorithm.
    Modifies the list in-place.
    """
    n = len(arr)
    
    # Outer loop to access each element in the list
    for i in range(n):
        # Flag to track if any swaps happen during this pass
        swapped = False
        
        # Inner loop to compare adjacent elements
        # The last i elements are already sorted, so we skip them
        for j in range(0, n - i - 1):
            # Compare adjacent items
            if arr[j] > arr[j + 1]:
                # Swap elements using Pythonic tuple unpacking
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                # Set flag to True because a swap occurred
                swapped = True
                
        # If no two elements were swapped in the inner loop, the list is sorted
        if not swapped:
            break

# Example execution to test the code
if __name__ == "__main__":
    sample_data = [64, 34, 25, 12, 22, 11, 90]
    print("Original array:", sample_data)
    
    bubble_sort(sample_data)
    print("Sorted array:  ", sample_data)
    
