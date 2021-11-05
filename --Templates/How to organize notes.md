# How to organize notes
All your notes are belong to us

### Emerging Structure
000s	[[INDEX]]
040s	[[Interests]]
080s	[[Business]]
090s	[[PKM]] & [[Lists]]
100s	[[Ideas]]
Note: PKM means personal knowledge management

### Graph organization of MOC
```md
	INDEX --> Interests
		Interests --> Statistics
		Interests --> Programming
			Programming --> Vim
			Programming --> Bash
			Programming --> Python
			Programming --> R
			Programming --> C++
			Programming --> LaTeX
			Programming --> Groff
	INDEX --> Business
		Business --> YouTube
	INDEX --> PKM
	INDEX --> Lists	
	INDEX --> Ideas
	
```
### Saved Searches
```md
~/\[\[[\\d\-]+\]\]/ 	: Note with all orphans (no outgoing links)
/^([a-zA-Z0-9._%-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,6})*$/	: Find emails
/\[@.*?\]\]				: to find people tags in content 
content: 				: Searches document content only
tag: 					: Searches tags only

```

### Tag Definitions & Groupings
```md

#📥️ ==Seed box 	| items that i am / will be actively working on==
#🌱️ ==Seedlings 	| distilled from literature notes==
#🌞️ ==Incubator 	| items not yet ready for planting or in need of planting==
#🌲️ ==Evergreen 	| forest notes==

#✅️ ==Items that have tasks that i need to complete== 

#🗺️ ==Maps of Content (the emerging organizational structure)== 

#⚙️ ==General utilities i use in this system== 
	[[✏️ Workbench]] 
	[[♻️ Flows]] 
	[[🔌️ Plugins]] 
	[[🛑 Thinking About That]] 

#❗️ ==IMPORTANT== 

#🏷️ ==Tag Notes== 
	[[🔗️☁️]]
	
```

### Types of Content
Naming content this way makes it easier to search for them
```md
@	: Person
{ 	: Books, eBooks, or Audio Books 
! 	: Tweets 
% 	: Podcasts / Audio media 
+: 	YouTube Videos 
(	: Web Articles or Publications, Newspapers, etc. 
&	: Research Paper 
-:	^thisisatest

```

### Simple Drawing Creation
https://excalidraw.com/

### Build Index of Links & Counts
Run this code in python to generate an index of links
#### Code
```py
egrep -ohsr --exclude-dir='.\*' "\\\[\\\[\[A-Za-z0-9 \_@ÄÖÜäöüß\\'\\!\\?\\.\\(\\)\\-\]+\\\]\\\]" -- \* | sed -e 's/\[\[:space:\]\]#/#/' | sort | uniq -c | sort -r -t# -k2  \> "🔗️☁️.md"
```

```python
egrep -ohsr --exclude-dir='.*' "\[\[[A-Za-z0-9 _@ÄÖÜäöüß\'\!\?\.\(\)\-]+\]\]" -- * | sed -e 's/[[:space:]]#/#/' | sort | uniq -c | sort -r -t# -k2  > "🔗️☁️.md"
```



![[Pasted image 20210321221752.png]]

![[Pasted image 20210321221845.png]]

![[Pasted image 20210321221911.png]]

![[Pasted image 20210321221926.png]]