# awaitility
비동기 로직을 테스트 할수 있게 도와주는 lib. 

예제
```
@Async("threadPoolTaskExecutor")
@Transactional
public void addLikePost(Long memberUsid, Long postNo) {
	PostLike postLike = new PostLike(new PostLikeIdentity(memberUsid, postNo));
		postLikeRepository.save(postLike);

         	publisher.publishEvent(new PostLikeAddedEvent(postNo));
}

@TransactionalEventListener
@Async("threadPoolTaskExecutor")
public void postLikeAddeddHandler(PostLikeAddedEvent event) {
	log.debug("게시글 좋아요 이벤트 처리 : {}", event.getPostNo());
	postService.increaseLikeCount(event.getPostNo(), 1);
}

```

```
@Test(timeout = 2000)
public void test_게시글좋아요_시_게시글전체_좋아요수가_갱신되어야한다() {
	Post post = postService.fetchPost(POST_NO);
	int oldPostLikeCount = post.getLikeCount();

	postLikeService.addLikePost(14L, POST_NO);

	await().until(() -> postService.fetchPost(POST_NO).getLikeCount() == (oldPostLikeCount + 1));
}

```