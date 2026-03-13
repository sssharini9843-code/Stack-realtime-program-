class Node:
def __init__(self, data):
self.data = data
self.next = None

class StackADT:
def __init__(self):
self.top = None

def push(self, data):
"""Insert at the top (Beginning of list)"""
new_node = Node(data)
new_node.next = self.top
self.top = new_node
print(f"Action '{data}' recorded.")

def pop(self):
"""Remove from the top"""
if self.top is None:
return "Error: Stack Underflow (Nothing to undo)"
popped_data = self.top.data
self.top = self.top.next
return popped_data

def display(self):
"""Traverse and show the stack"""
if not self.top:
print("Stack is empty.")
return
print("\n--- Current Stack (Top to Bottom) ---")
curr = self.top
while curr:
print(f"| {curr.data} |")
curr = curr.next
print("----------")

# Main execution loop
def main():
stack = StackADT()

# Simulating a real-time session
actions = [("push", "Type 'Hello'"), ("push", "Type 'World'"), ("display", ""),
("pop", ""), ("display", ""), ("push", "Type 'Python'"), ("display", "")]

for action, val in actions:
print(f"\nExecuting: {action} {val}")
if action == "push": stack.push(val)
elif action == "pop": print(f"Undid: {stack.pop()}")
elif action == "display": stack.display()

if __name__ == "__main__":
main()


Output:
Executing: push Type 'Hello'
Action 'Type 'Hello'' recorded.

Executing: push Type 'World'
Action 'Type 'World'' recorded.

Executing: display
--- Current Stack (Top to Bottom) ---

| Type 'World' |
| Type 'Hello' |
----------
Executing: pop
Undid: Type 'World'
Executing: display
--- Current Stack (Top to Bottom) ---

| Type 'Hello' |
----------
Executing: push Type 'Python'
Action 'Type 'Python'' recorded.
Executing: display
--- Current Stack (Top to Bottom) ---

| Type 'Python' |
| Type 'Hello' |
----------
