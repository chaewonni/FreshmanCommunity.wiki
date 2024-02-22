회원로직, 게시글 crud, 댓글 crud, 게시글 좋아요, 댓글 좋아요까지 다 구현한 후에 포스트맨으로 전체적으로 한 번씩 확인을 해주었다.

 



# 회원탈퇴 오류
 

근데... 회원로직만 테스트했을 땐 잘 됐던 회원탈퇴가 갑자기

![](https://github.com/chaewonni/FreshmanCommunity/assets/113420297/cf9830fd-f4a6-47d7-a7b7-1a09cfeb373d)

 이런 오류가 뜨면서 안됐다..ㅜㅜ 


trace를 잘 읽어보니 외래키 제약조건과 관련된 문제였다. 

member 테이블에서 member_id를 기반으로 한 행을 삭제하려고 시도했으나, article 테이블에 member_id를 참조하는 외래 키(FK6l9vkfd5ixw8o8kph5rj1k7gu)가 있어서 해당 작업이 실패한 것이다.

 

즉 로그인한 회원이 게시글을 쓴 상태에서 탈퇴를 하려니, 게시글에서 회원의 정보를 외래키로 갖고 있기 때문에 게시글 - 회원 간 제약조건을 설정하지 않으면 회원의 정보를 지울 수 없다(회원 탈퇴를 할 수 없다)는 것이다. 

 

생각해보니 게시글 북마크와 댓글 좋아요 엔티티를 구현할 때도 

```
public class Bookmark {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne
    @JoinColumn(name = "member_id")
    @OnDelete(action = OnDeleteAction.CASCADE)
    private Member member;

    @ManyToOne
    @JoinColumn(name = "article_id")
    @OnDelete(action = OnDeleteAction.CASCADE)
    private Article article;
``` 

이렇게 @OnDelete(action = OnDeleteAction.CASCADE)를 사용해서 멤버 즉 회원이 지워지면, 북마크 릴레이션도 자동으로 삭제되게 외래키 제약조건을 설정해주었다. 그러니 로그인한 회원이 어떤 게시글들을 북마크하고 (자신이 쓰지 않은 게시글들 중에) 탈퇴를 해도, 탈퇴하는 동시에 북마크 릴레이션도 자동으로 삭제가 되기 때문에 아무 오류도 나타나지 않았던 것이다..!


***

 
# 회원탈퇴를 해도 회원이 작성했던 게시글과 댓글은 남아있게 하고 싶다면,,,?
회원 탈퇴를 하면 계정 자체가 사라지는 것이기 때문에 그 회원이 북마크했던 db들은 남겨둘 필요가 없지만, 

탈퇴한 회원이 작성했던 게시글과 댓글은 남아있게 하고 싶었다. 

 

그럼 멤버가 지워지면, article과 comment 테이블에서 member_id 컬럼을 null로 만들면 되겠다!!고 생각하고 

```
public class Comment {
    .
    .
    .

    @OnDelete(action = OnDeleteAction.SET_NULL)
    @ManyToOne
    @JoinColumn(name="member_id")
    private Member member;
    
    .
    .
    .
}
```

```
Copy
public class Article {
    .
    .
    .

    @OnDelete(action = OnDeleteAction.SET_NULL)
    @ManyToOne
    @JoinColumn(name="member_id")
    private Member member;
    
    .
    .
    .
}
```

@OnDelete(action = OnDeleteAction.SET_NULL)를 추가해주었다!!

 
![](https://github.com/chaewonni/FreshmanCommunity/assets/113420297/cbb4f2f7-b35d-49b7-812f-08e07392058b)

짜잔. member_id 컬럼이 null로 바뀐 것을 볼 수 있다. 


***
 

# 이번엔 게시글 조회가 안되네,,?
 

그런데 이번엔 회원 탈퇴처리를 한 후에 게시글을 조회해봤더니 

![](https://github.com/chaewonni/FreshmanCommunity/assets/113420297/60574539-2cb4-4fd2-b05b-0a0c03a6ea62)

NullPointerException이 발생하였다..... 

회원이 탈퇴함에 따라 게시글과 연결된 회원 정보가 'null'로 설정된 것 까지는 잘 했는데,,,

 

 

이 상황에서 발생한 NullPointerException 오류는 게시글을 조회하는 과정에서 해당 게시글을 작성한 회원의 정보를 참조하려고 했으나, 회원 정보가 이미 'null'로 설정되어 있기 때문에 발생한 것이다. 즉 회원 정보가 'null'이 될 수 있다는 점을 체크하지 않고 회원 정보가 있을 때만을 고려하여 (null이 아닐 때만을 고려하여) 코드 구현을 했기 때문이다..!!

 

trace를 보니 DTO 변환 로직을 수정해야 함을 알 수 있었다. 

즉  ArticleReadDto.createArticleDto 메소드를 수정하여 null 상황을 안전하게 처리하도록 변경하여, 게시글의 회원 정보가 null이라면 이를 감안한 로직을 구현하면 된다.


***
 

# 해결방법
```
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.Getter;
import lombok.NoArgsConstructor;
import teamFive.freshmanCommunity.entity.Major;

public class MemberInfoDto {
    private Long id;
    private String memberName;
    private String studentId;
    private Major major;


    public static MemberInfoDto createMemberDto(Member member){
        return new MemberInfoDto(
                member.getId(),
                member.getMemberName(),
                member.getStudentId(),
                member.getMajor()
        );
    }
}
``` 

먼저, MemberInfoDto 클래스를 만들었다. 이 dto는 게시글과 연결된 회원의 ID, 이름, 학번, 전공 등의 기본 정보를 포함하고 있다. 이 dto는 게시글 조회의 응답 dto인 articleReadDto에서 사용된다. 또한 createMemberDto 생성 메서드도 만들어주었다.

 



 ``` 
    public static ArticleReadDto createArticleReadDto(Article n) {
        MemberInfoDto memberInfo = null;

        if(n.getMember() != null) {
            MemberInfoDto dto = MemberInfoDto.createMemberDto(n.getMember());
            memberInfo = new MemberInfoDto(
                    dto.getId(),
                    dto.getMemberName(),
                    dto.getStudentId(),
                    dto.getMajor()
            );
        }

        return new ArticleReadDto(
                n.getId(),
                n.getTitle(),
                n.getContent(),
                n.getBookmarkCount(),
                n.getCreateDate(),
                memberInfo,
                n.getMajor()
        );
    }
 ```

그리고 게시글 조회의 응답 dto인 ArticleReadDto의 createArticleReadDto인 생성 메서드에 위에서 만들어둔 memberInfo를 이용하여 'null'을 안전하게 처리하는 로직을 구현하였다. 이를 통해 회원 정보가 'null'인 경우에도 시스템이 정상적으로 작동하게 해주었다.

 

- 먼저 MemberInfoDto 타입의 변수 memberInfo를 선언하고, 그 초기값으로 null을 할당해 주었다. 이는 memberInfo 변수가 아직 어떠한 객체도 참조하고 있지 않음을 의미한다.

 

- 그 다음 if(article.getMember() != null) 을 통해 게시글과 연결된 회원 정보가 존재하는지 확인하고, 회원 정보가 존재하면 MemberInfoDto의 createMemberDto 생성메서드를 사용하여 dto를 생성해주었다.

 

- 그 다음 MemberInfoDto를 포함하여 ArticleReadDto를 생성하여 memberInfo가 있다면 (null이 아니라면), 위에서 생성한 memberInfoDto를 반환해주고, memberInfo가 없다면 (null이라면) null을 반환해주도록 하였다.

 
![](https://github.com/chaewonni/FreshmanCommunity/assets/113420297/a7384ca7-e2da-4b24-9703-e7d9301f5a8a)

 

다시 포스트맨으로 게시글 조회를 해보면, 회원이 탈퇴해도 NullPointerException 오류가 발생하지 않고 null로 잘 뜨는걸 확인할 수 있다!!

이것 외에도 댓글 - 회원(멤버), 전공 - 회원(멤버) 간에도 SET_NULL 제약조건을 걸어주었다.

휴,,, 개발을 하다보면 생각지 못한 오류들이 너무 많다. 그치만 또 다 처리하고 해결하면 더 뿌듯함이 큰 거 같다.

계속 파이팅!