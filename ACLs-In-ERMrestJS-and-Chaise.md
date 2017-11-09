In this document we will summarize all the related issues and discussion about ACLs.

- [Limitations](https://github.com/informatics-isi-edu/ermrestjs/issues/515):
  - `select:false`, `enumerate:true`. All the APIs in chaise and ermrestjs assume that if you can access the model, you can access the data. This can cause erratic behaviors in chaise. We discussed that the same way that ermrest is pruning the keys and foreign keys in case of `select:false` for their columns, we might be able to do the same for columns too. But since chaise won't be the only client that is using ermrest, we decided to not do that for now.
- Work-around and fixes:
  - [Reload Chaise After Anonymous Login](https://github.com/informatics-isi-edu/chaise/issues/1366)
  - [Force Login in recordedit](https://github.com/informatics-isi-edu/chaise/issues/1339).
