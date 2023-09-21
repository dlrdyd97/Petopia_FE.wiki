## ✔️ 여행추천 게시판
* 게시판 기능
* 추천 기능 및 관심목록 저장 기능
* 조회,추천순 목록 기능
* 게시글 CRUD
* 신고 기능


## 📷 사진
<details>
  <summary><b>여행추천 1 ( 조회 , 추천 순 목록 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/5fa1a8c7-0eab-410e-b906-66da8dccc5ad">
</div>
</details>

<details>
  <summary><b>여행추천 2 ( 게시글 목록 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/3b392b19-a349-4282-a8ff-d53ee42de06a">
</div>
</details>

<details>
  <summary><b>여행추천 3 ( 게시글 상세내용 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/1da4961f-6c7e-400d-a0ec-dd531d472776">
</div>
</details>

<details>
  <summary><b>여행추천 4 ( 게시글 신고 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/cffde2df-a5fe-4582-ac39-a886cd4ad094">
</div>
</details>

<details>
  <summary><b>여행추천 5 ( 게시글 작성 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/03e9aecc-56bf-497c-a766-a499336dfb30">
</div>
</details>



## 💻 코드
<details>
  <summary><b>BoardDTO.java</b></summary>
<div markdown="1">

```java
@Getter
@Setter
@Entity
@Table(name = "posts")
public class BoardDTO implements Serializable{
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne
    @JoinColumn(name = "author_email", referencedColumnName = "email", foreignKey = @ForeignKey(name = "FK_posts_author_email"))
    private UsersDTO author;

    @Column(name = "title", nullable = false)
    private String title;

    @Column(name = "content", nullable = false, columnDefinition = "TEXT")
    private String content;

    @Column(name = "likes", nullable = false, columnDefinition = "INT DEFAULT 0")
    private int likes;

    @Column(name = "recommends", nullable = false, columnDefinition = "INT DEFAULT 0")
    private int recommends;

    @Column(name = "views", nullable = false, columnDefinition = "INT DEFAULT 0")
    private int views;

    @Column(name = "thumbnail_image")
    private String thumbnailImage;

    @Column(name = "report_count", nullable = false, columnDefinition = "INT DEFAULT 0")
    private int reportCount;

    @Enumerated(EnumType.STRING)
    @Column(name = "category", nullable = false)
    private BoardCategory category;

    @Enumerated(EnumType.STRING)
    @Column(name = "sub_category")
    private BoardSubCategory subCategory;

    @Column(name = "created_at", nullable = false, columnDefinition = "TIMESTAMP DEFAULT CURRENT_TIMESTAMP")
    private LocalDateTime createdAt;

    @Column(name = "updated_at", nullable = false, columnDefinition = "TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP")
    private LocalDateTime updatedAt;
    
    public enum BoardCategory {
    	FREE,
    	LOCAL,
    	TRAVEL
    }
    
    public enum BoardSubCategory {
    	SEOUL,
        GYEONGGI_N,
        GYEONGGI_S,
        INCHEON,
        GANGWON,
        CHUNGBUK,
        CHUNGNAM,
        GYEONGBUK,
        GYEONGNAM,
        JEONBUK,
        JEONNAM,
        GWANGJU,
        DAEGU,
        DAEJEON,
        SEJONG,
        BUSAN,
        ULSAN,
        JEJU
    }
    
}
```

</div>
</details>


<details>
  <summary><b>BoardRepository.java</b></summary>
<div markdown="1">     
  
```java
public interface BoardRepository extends JpaRepository<BoardDTO, Long>{
	
	public BoardDTO findByIdAndCategory(Long id, BoardCategory category);

	// 조회수 증가
	@Modifying
	@Transactional
	@Query(value="update posts set views = views + 1 where id = :id", nativeQuery=true)
	public void updateBoardView(Long id);
	
	// 게시글 수정
	@Modifying
	@Transactional
	@Query(value="update posts set title = :title, content = :content, updated_at = now() where id = :id", nativeQuery=true)
	public void updateBoard(Long id, String title, String content);
	
	// 여행추천 Best
	public List<BoardDTO> findTop3ByCategoryOrderByRecommendsDesc(BoardCategory category);
	
	// 여행추천 All
	public List<BoardDTO> findByCategoryOrderByCreatedAtDesc(BoardCategory category);
	
	// 여행추천 Best5
	public List<BoardDTO> findTop5ByCategoryOrderByRecommendsDesc(BoardCategory category);

	@Modifying
	@Transactional
	@Query(value="update posts set recommends = recommends + 1 where id = :id", nativeQuery=true)
	public void updateRecommends(Long id);
	
	@Modifying
	@Transactional
	@Query(value="update posts set recommends = recommends - 1 where id = :id", nativeQuery=true)
	public void deleteRecommend(Long id);

	@Modifying
	@Transactional
	@Query(value="update posts set likes = likes + 1 where id = :id", nativeQuery=true)
	public void updateInterest(Long id);

	@Modifying
	@Transactional
	@Query(value="update posts set likes = likes - 1 where id = :id", nativeQuery=true)
	public void deleteInterest(Long id);

	@Modifying
	@Transactional
	@Query(value="update posts set report_count = report_count + 1 where id = :id", nativeQuery=true)
	public void reportBoard(Long id);
	
	@Modifying
	@Transactional
	@Query(value="update posts set report_count = report_count - 1 where id = :id", nativeQuery=true)
	public void deleteReportBoard(Long id);

	public void deleteAllByAuthor_email(String email);

	public List<BoardDTO> getByAuthor_email(String email);

	public List<BoardDTO> findByContentContainingIgnoreCaseOrTitleContainingIgnoreCase(String title, String content);

	int countByAuthorEmail(String authorEmail);

}
```

</div>
</details>


<details>
  <summary><b>BoardService.java</b></summary>
<div markdown="1">     
  
```java
@Service
public class BoardService {

	private BoardRepository repository;
	private BoardImgRepository imgRepository;
	private TravelRepository travelRepository;
	private UserRecommendRepository userRecommendRepository;
	private UserInterestRepository userInterestRepository;
	private AdminReportRepository boardReportRepository;

	public BoardService(BoardRepository repository, BoardImgRepository imgRepository, TravelRepository travelRepository,
			UserRecommendRepository userRecommendRepository, UserInterestRepository userInterestRepository, AdminReportRepository boardReportRepository) {
		this.repository = repository;
		this.imgRepository = imgRepository;
		this.travelRepository = travelRepository;
		this.userRecommendRepository = userRecommendRepository;
		this.userInterestRepository = userInterestRepository;
		this.boardReportRepository = boardReportRepository;
	}

	// 게시글 작성
	public Long insertBoard(UsersDTO usersDTO, String title, String content, String thumbnailImage,
			BoardCategory boardCategory) {
		BoardDTO board = new BoardDTO();
		board.setAuthor(usersDTO);
		board.setTitle(title);
		board.setContent(content);
		board.setThumbnailImage(thumbnailImage);
		board.setCategory(boardCategory);
		board.setCreatedAt(LocalDateTime.now());
		board.setUpdatedAt(LocalDateTime.now());
		return repository.save(board).getId();
	}

	// 파일 업로드
	public void saveuploadfiles(String uploadfiles, BoardDTO board) {
		BoardImgDTO imgs = new BoardImgDTO();
		imgs.setImageUrl(uploadfiles);
		imgs.setPost(board);
		imgRepository.save(imgs);
	};

	// 게시글 상세
	public BoardDTO selectBoard(Long id, BoardCategory boardCategory) {
		repository.updateBoardView(id);
		return repository.findByIdAndCategory(id, boardCategory);
	}

	public List<BoardImgDTO> selectBoardImg(Long post_id) {
		return imgRepository.findAllByPost_id(post_id);
	}

	@Transactional
	// 게시글 삭제
	public void deleteBoard(Long id) {
		userRecommendRepository.deleteByPost_id(id);
		userInterestRepository.deleteByPost_id(id);
		travelRepository.deleteByPost_id(id);
		imgRepository.deleteByPost_id(id);
		boardReportRepository.deleteByPost_id(id);
		repository.deleteById(id);
	}

	// 게시글 수정
	public void updateBoard(Long id, String title, String content) {
		repository.updateBoard(id, title, content);
	}

	// 여행추천 Best
	public List<BoardDTO> selectTravelBoardBest(BoardCategory category) {
		return repository.findTop3ByCategoryOrderByRecommendsDesc(category);
	}

	// 여행추천 Best5
	public List<BoardDTO> selectTravelBoardBest5(BoardCategory category) {
		return repository.findTop5ByCategoryOrderByRecommendsDesc(category);
	}

	public List<BoardDTO> getByAuthor_email(String email) {
		return repository.getByAuthor_email(email);
	}

	// 게시글 추천 감소
	public void deleteRecommend(Long id) {
		repository.deleteRecommend(id);
	}

	// 게시글 좋아요 감소
	public void deleteInterest(Long id) {
		repository.deleteInterest(id);
	}

	// 게시글 신고 감소
	public void deleteReportBoard(Long id) {
		repository.deleteReportBoard(id);
	}

	public List<BoardDTO> selectBoardAll(BoardCategory category) {
		return repository.findByCategoryOrderByCreatedAtDesc(category);
	}
	
	public List<BoardDTO> selectTravelBoardSearch(String title, String content) {
		return repository.findByContentContainingIgnoreCaseOrTitleContainingIgnoreCase(title, content);
	}
	
	// 내 작성글 카운트
	public int myPostcountByAuthorEmail(String authorEmail) {
		return repository.countByAuthorEmail(authorEmail);
	}
	

}
```

</div>
</details>


<details>
  <summary><b>BoardController.java</b></summary>
<div markdown="1">     
  
```java
@RestController
public class BoardController {
	
	private BoardService boardService;

	public BoardController(BoardService boardService) {
		super();
		this.boardService = boardService;
	}

	Long boardid;
	String thumbnail = "";
	// 게시글 작성
	@RequestMapping("/board/write")
	public Long insertBoard(@RequestBody BoardDTO board) {
		thumbnail = UUID.randomUUID().toString().replaceAll("-", "")+".jpg";
		boardid = boardService.insertBoard(board.getAuthor(), board.getTitle(), board.getContent(), thumbnail, board.getCategory());
		return boardid;
	}

	// 파일 업로드
	@RequestMapping("/board/uploadfiles")
	public void uploadfiles(@RequestBody MultipartFile[] uploadfiles) throws IOException {
		for (MultipartFile file : uploadfiles) {
			if (thumbnail.length() != 0) {
				File storedFilename = new File(thumbnail);
				file.transferTo(storedFilename);
				BoardDTO boardDTO = new BoardDTO();
				boardDTO.setId(boardid);
				boardService.saveuploadfiles(storedFilename.toString(), boardDTO);
				thumbnail = "";
				continue;
			}
			if (!file.isEmpty()) {
				File storedFilename = new File(UUID.randomUUID().toString().replaceAll("-", "")+".jpg");
				file.transferTo(storedFilename);
				BoardDTO boardDTO = new BoardDTO();
				boardDTO.setId(boardid);
				boardService.saveuploadfiles(storedFilename.toString(), boardDTO);
			}
		}
	}
	
	// 게시글 상세
	@PostMapping("/board/detail")
	public BoardDTO selectBoard(@RequestBody BoardDTO board) {
		return boardService.selectBoard(board.getId(), board.getCategory());
	}
	
	@PostMapping("/board/detailimg")
	public List<BoardImgDTO> selectBoardImg(@RequestBody BoardImgDTO boardimg) {
		return boardService.selectBoardImg(boardimg.getPost().getId());
	}
	
	// 게시글 삭제
	@PostMapping("/board/delete")
	public void deleteBoard(@RequestBody BoardDTO board) {
		boardService.deleteBoard(board.getId());
	}
	
	Long updateboardid;
	// 게시글 수정
	@RequestMapping("/board/update")
	public void updateBoard(@RequestBody BoardDTO board) {
		updateboardid = board.getId();
		boardService.updateBoard(board.getId(), board.getTitle(), board.getContent());
	}
	
	// 게시글 수정 파일 업로드
	@RequestMapping("/board/uploadfilesupdate")
	public void updateuploadfiles(@RequestBody MultipartFile[] uploadfiles) throws IOException {
		for (MultipartFile file : uploadfiles) {
			if (!file.isEmpty()) {
				File storedFilename = new File(UUID.randomUUID().toString().replaceAll("-", "")+".jpg");
				file.transferTo(storedFilename);
				BoardDTO boardDTO = new BoardDTO();
				boardDTO.setId(updateboardid);
				boardService.saveuploadfiles(storedFilename.toString(), boardDTO);
			}
		}
	}
	
	// 여행추천 Best3
	@PostMapping("/travelboard/travelbest")
	public List<BoardDTO> selectTravelBoardBest(@RequestBody BoardDTO board) {
		return (List<BoardDTO>)boardService.selectTravelBoardBest(board.getCategory());
	}
	
	// 여행추천 All
	@PostMapping("/travelboard/travelall")
	public List<BoardDTO> selectBoardAll(@RequestBody BoardDTO board) {
		return (List<BoardDTO>)boardService.selectBoardAll(board.getCategory());
	}
	
	// 여행추천 Best5
	@PostMapping("/travelboard/travelbest5")
	public List<BoardDTO> selectTravelBoardBest5(@RequestBody BoardDTO board) {
		return (List<BoardDTO>)boardService.selectTravelBoardBest5(board.getCategory());
	}
	
	@PostMapping("/travelboard/search")
	public List<BoardDTO> selectTravelBoardSearch(@RequestBody BoardDTO board) {
		return (List<BoardDTO>)boardService.selectTravelBoardSearch(board.getTitle(), board.getContent());
	}
	
	@GetMapping("/myPostCount")
	public int myPostCountByWriterEmail(@RequestParam("email") String email) {
		return boardService.myPostcountByAuthorEmail(email);
	}
}
```

</div>
</details>


<details>
  <summary><b>BoardImgDTO.java</b></summary>
<div markdown="1">     
  
```java
@Getter
@Setter
@Entity
@Table(name = "post_images")
public class BoardImgDTO {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne
    @JoinColumn(name = "post_id", referencedColumnName = "id", foreignKey = @ForeignKey(name = "FK_post_images_post_id"))
    private BoardDTO post;

    @Column(name = "image_url", nullable = false)
    private String imageUrl;
}
```

</div>
</details>

<details>
  <summary><b>BoardImgRepository.java</b></summary>
<div markdown="1">     
  
```java
public interface BoardImgRepository extends JpaRepository<BoardImgDTO, Long>{

	List<BoardImgDTO> findAllByPost_id(Long post_id);

	void deleteByPost_id(Long id);

}
```

</div>
</details>

<details>
  <summary><b>TravelBoardDTO.java</b></summary>
<div markdown="1">     
  
```java
@Getter
@Setter
@Entity
@Table(name = "travel_info")
public class TravelBoardDTO {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;

    @ManyToOne
    @JoinColumn(name = "post_id", referencedColumnName = "id", nullable = false, foreignKey = @ForeignKey(name = "FK_travel_info_posts"))
    private BoardDTO post;

    @Column(name = "place_name", nullable = false)
    private String placeName;

    @Enumerated(EnumType.STRING)
    @Column(name = "category" ,nullable = false)
    private Category category;

    @Column(name = "description")
    private String description;

    //@Enumerated(EnumType.STRING)
    @Column(name = "pet_provisions", nullable = false)
    //private PetProvisions petProvisions;
    private String petProvisions;

    @Column(name = "pet_provisions_etc")
    private String petProvisionsEtc;


    public enum Category {
        RESTAURANT,
        CAFE,
        PARK,
        ACCOMMODATION,
        ETC
    }

//    public enum PetProvisions {
//        PET_SUPPLIES_PROVIDED,
//        PET_SNACK,
//        PET_MANNER_BELT,
//        NO_LARGE_DOG_ALLOWED,
//        ETC
//    }
}

```

</div>
</details>

<details>
  <summary><b>TravelRepository.java</b></summary>
<div markdown="1">     
  
```java
public interface TravelRepository extends JpaRepository<TravelBoardDTO, Integer>{
	
	public TravelBoardDTO findByPost_id(Long post_id);

	public void deleteByPost_id(Long id);
	
}

```

</div>
</details>

<details>
  <summary><b>TravelService.java</b></summary>
<div markdown="1">     
  
```java
@Service
public class TravelService {

	private TravelRepository repository;

	public TravelService(TravelRepository repository) {
		this.repository = repository;
	}

	public void insertTravelBoardInfo(BoardDTO boardDTO, String placename, Category category,
			String petProvisions) {
		TravelBoardDTO travelboard = new TravelBoardDTO();
		travelboard.setPost(boardDTO);
		travelboard.setPlaceName(placename);
		travelboard.setCategory(category);
		travelboard.setPetProvisions(petProvisions);
		repository.save(travelboard);
	}
	
	public TravelBoardDTO selectTravelBoardInfo(Long post_id) {
		return repository.findByPost_id(Long.valueOf(post_id));
	}
	
	@Transactional
	public void updateTravelBoardInfo (BoardDTO boardDTO, String placename, Category category,
			String petProvisions) {
		repository.deleteByPost_id(boardDTO.getId());
		TravelBoardDTO travelboard = new TravelBoardDTO();
		travelboard.setPost(boardDTO);
		travelboard.setPlaceName(placename);
		travelboard.setCategory(category);
		travelboard.setPetProvisions(petProvisions);
		repository.save(travelboard);
	}
	
}

```

</div>
</details>

<details>
  <summary><b>TravelController.java</b></summary>
<div markdown="1">     
  
```java

@RestController
@RequestMapping("/travel")
public class TravelController {

	private TravelService travelService;

	public TravelController(TravelService travelService) {
		super();
		this.travelService = travelService;
	}

	@PostMapping("/writeinfo")
    public void insertTravelBoardInfo(@RequestBody TravelBoardDTO travelDTO) {
        travelService.insertTravelBoardInfo(travelDTO.getPost(), travelDTO.getPlaceName(),
               travelDTO.getCategory(), travelDTO.getPetProvisions());
    }
	
	@PostMapping("/getinfo")
    public TravelBoardDTO selectTravelBoardInfo(@RequestBody TravelBoardDTO travelDTO) {
        return travelService.selectTravelBoardInfo(travelDTO.getPost().getId());
    }
	
	@PostMapping("/updateinfo")
    public void updateTravelBoardInfo(@RequestBody TravelBoardDTO travelDTO) {
        travelService.updateTravelBoardInfo(travelDTO.getPost(),
                travelDTO.getPlaceName(),travelDTO.getCategory(), travelDTO.getPetProvisions());
    }
}
```

</div>
</details>


