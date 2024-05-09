[Tree (data structure)](https://en.wikipedia.org/wiki/Tree_(data_structure))

**1. Tree Node Definition:**
```kotlin
class TreeNode(var value: Int) {
    var left: TreeNode? = null
    var right: TreeNode? = null
}
```

**2. Insertion:**
```kotlin
fun insert(root: TreeNode?, value: Int): TreeNode {
    if (root == null) {
        return TreeNode(value)
    }
    if (value < root.value) {
        root.left = insert(root.left, value)
    } else {
        root.right = insert(root.right, value)
    }
    return root
}
```

**3. Search:**
```kotlin
fun search(root: TreeNode?, value: Int): Boolean {
    if (root == null) {
        return false
    }
    if (root.value == value) {
        return true
    }
    return if (value < root.value) {
        search(root.left, value)
    } else {
        search(root.right, value)
    }
}
```

**4. Deletion:**
```kotlin
fun delete(root: TreeNode?, value: Int): TreeNode? {
    if (root == null) return root

    if (value < root.value) {
        root.left = delete(root.left, value)
    } else if (value > root.value) {
        root.right = delete(root.right, value)
    } else {
        if (root.left == null) return root.right
        else if (root.right == null) return root.left

        root.value = minValue(root.right!!)
        root.right = delete(root.right, root.value)
    }
    return root
}

fun minValue(node: TreeNode): Int {
    var current = node
    while (current.left != null) {
        current = current.left!!
    }
    return current.value
}
```

**5. Traversal (In-order):**
```kotlin
fun inorderTraversal(root: TreeNode?) {
    if (root != null) {
        inorderTraversal(root.left)
        print("${root.value} ")
        inorderTraversal(root.right)
    }
}
```

**6. Traversal (Pre-order):**
```kotlin
fun preorderTraversal(root: TreeNode?) {
    if (root != null) {
        print("${root.value} ")
        preorderTraversal(root.left)
        preorderTraversal(root.right)
    }
}
```

**7. Traversal (Post-order):**
```kotlin
fun postorderTraversal(root: TreeNode?) {
    if (root != null) {
        postorderTraversal(root.left)
        postorderTraversal(root.right)
        print("${root.value} ")
    }
}
```
**8. Height of Tree:**
```kotlin
fun height(root: TreeNode?): Int {
    if (root == null) return -1
    return maxOf(height(root.left), height(root.right)) + 1
}
```

**9. Minimum Value in Tree:**
```kotlin
fun minValue(root: TreeNode?): Int {
    var current = root
    while (current?.left != null) {
        current = current.left
    }
    return current!!.value
}

```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```
```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```


