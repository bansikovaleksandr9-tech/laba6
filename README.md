class Node:
    def __init__(self, value):
        self.value = value
        self.left = None
        self.right = None

class SimpleBST:
    def __init__(self):
        self.root = None
    
    def insert(self, value):
        """Вставка элемента"""
        self.root = self._insert_recursive(self.root, value)
        print(f"Вставлено: {value}")
    
    def _insert_recursive(self, root, value):
        if root is None:
            return Node(value)
        
        if value < root.value:
            root.left = self._insert_recursive(root.left, value)
        elif value > root.value:
            root.right = self._insert_recursive(root.right, value)
        
        return root
    
    def find_smallest(self):
        """Вариант 4: Нахождение минимального элемента"""
        if self.root is None:
            return None
        
        current = self.root
        while current.left is not None:
            current = current.left
        
        return current.value
    
    def print_tree(self):
        """Визуализация дерева"""
        print("\nДЕРЕВО:")
        self._print_recursive(self.root, 0)
        print()
    
    def _print_recursive(self, root, level):
        if root is None:
            return
        
        self._print_recursive(root.right, level + 1)
        
        print("   " * level, end="")
        print(root.value)
        
        self._print_recursive(root.left, level + 1)
    
    def inorder(self):
        """Симметричный обход (отсортированный)"""
        print("\nОТСОРТИРОВАННЫЙ ОБХОД:")
        self._inorder_recursive(self.root)
        print()
    
    def _inorder_recursive(self, root):
        if root is not None:
            self._inorder_recursive(root.left)
            print(root.value, end=" ")
            self._inorder_recursive(root.right)



if __name__ == "__main__":
    tree = SimpleBST()
    
    print("=" * 50)
    print("ВАРИАНТ 4: Нахождение минимального элемента")
    print("=" * 50)
    
   
    try:
        n = int(input("\nСколько чисел хотите ввести? "))
        
       
        print("\nВСТАВКА:")
        for i in range(n):
            value = int(input(f"Введите число {i+1}: "))
            tree.insert(value)
        
        
        tree.print_tree()
        
        
        tree.inorder()
        
        
        min_value = tree.find_smallest()
        print(f"\nМИНИМАЛЬНЫЙ ЭЛЕМЕНТ: {min_value}")
        
    except ValueError:
        print("Ошибка: введите целое число!")
    
    print("\n" + "=" * 50)
