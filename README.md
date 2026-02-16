# 112-linked-list
class Node:
def init _(self, key, val, next=None):
self.key, self.val, self.next = key, val, next
class HashTable
def init _(self, size):
self.size = size
self.table = [None] *size
def put(self, k, v):
idx = hash(k) % self.size
self.tablelidx]= Node(k, v, self.table[idx])
def get(self. k)
curr = self.tablelhash(k) % self.size)while curr:
if curr.key == k: return curr.val
curr = curr.next
return None
ht = HashTable(5)ht put("ID_1", "Alice")print(ht.get("ID_1"))Output:
Alice
