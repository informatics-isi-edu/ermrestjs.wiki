In this document we will summarize all the related issues and discussion about ACLs.

- [Limitations](https://github.com/informatics-isi-edu/ermrestjs/issues/515):
  - `select:false`, `enumerate:true`. All the APIs in chaise and ermrestjs assume that if you can access the model, you can access the data. This can cause erratic behaviors in chaise.
- Work-around and fixes:
  - [Reload Chaise After Anonymous Login](https://github.com/informatics-isi-edu/chaise/issues/1366)
  - [Force Login in recordedit](https://github.com/informatics-isi-edu/chaise/issues/1339).
