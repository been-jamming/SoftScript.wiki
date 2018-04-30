<h1>Documentation - hollow_lists.c</h1>
This file handles one of the lowest level data structures in the SoftScript source.<br><br>
In the code, a "hollow list" is a balanced binary tree indexed by an unsigned integer. In other words, it's an array that uses an amount of memory proportional to the number of elements stored, not to the number of elements it can hold.<br><br>
<h2>struct hollow_list</h2>
In <code>hollow_lists.h</code>:<br><br>
<pre>
typedef struct hollow_list hollow_list;<br>
struct hollow_list{
&#9;unsigned int size;
&#9;void *value;
&#9;bool *written;
&#9;hollow_list *children;
};
</pre><br><ul>
<li><code>unsigned int size</code><br><code>size</code> specifies how many bits are used for the index to the hollow list. A hollow list with a <code>size</code> value of <code>5</code> would be able to store 2^5=32 values. In such a list, all indicies from 0 to 31 would be valid.</li>
<li><code>void *value</code><br><code>value</code> has a somewhat misleading name. Value stores the value of the <b>0th</b> index of the hollow list. A value of <code>(void *) 0</code> used in the code or <code>NULL</code> represents an empty index. All other indicies are stored as a part of <code>children</code></li>
<li><code>bool *written</code><br><code>written</code> is a variable which stores which elements of the list <code>children</code> have been written to. In effect, it represents which bits have been used in the index.</li>
<li><code>hollow_list *children</code><br><code>children</code> is a list of child hollow lists contained within the hollow list. <code>children[index]</code> will only point to a valid hollow list if <code>written[index] != 0</code>. Each child's <code>size</code> value will be exactly <code>size - 1</code> of the parent except if the parent's <code> size == 0</code>, in which case, <code>children</code> and <code>written</code> will not be valid lists.</li>
</ul>
<hr>
<pre>
hollow_list hollow_list_create(unsigned int size);
</pre>
Creates and returns a hollow list with a <code>size</code> value equal to the <code>size</code> argument.
<hr>
<pre>
void hollow_list_free(hollow_list *l, void (*free_values)(void *));
</pre>
Frees the memory associated with a hollow list pointed to by <code>l</code>. The second argument <code>free_values</code> is a function which, when passed a pointer to a value stored in the hollow list, will free the memory at that pointer.
<hr>
<pre>
void *hollow_list_read(hollow_list *l, unsigned int index);
</pre>
Returns a pointer to the value stored at index <code>index</code> of the hollow list which is pointed to by <code>l</code>.
<hr>
<pre>
void hollow_list_write(hollow_list *l, unsigned int index, void *value);
</pre>
Stores a value pointed to by <code>value</code> at index <code>index</code> of the hollow list which is pointed to by <code>l</code>.