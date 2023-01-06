If something is paginated it has query options:
- page - how many pages of objects have been delivered
- size - how big is a page
- Page 4 of objects http://service/potsts/{post_id}/comments?page=4
- Page 4 of objects but 40 per page http://service/posts/{post_id}/comments?page=4&size=40
- 1 based indexing. First page is 1.