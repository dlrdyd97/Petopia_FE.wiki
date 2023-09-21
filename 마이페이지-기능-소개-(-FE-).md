## ✔️ 마이페이지
* 프로필 사진 등록 및 수정
* 회원정보 수정 및 탈퇴
* 관심목록으로 등록한 게시글 열람 기능
* 작성한 리뷰 관리
* 1:1 문의 CRUD


## 📷 사진
<details>
  <summary><b>마이페이지 1 ( 전체 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/b3949717-ef81-45f6-8819-478f9447b801">
</div>
</details>

<details>
  <summary><b>마이페이지 2 ( 회원정보 수정 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/d0338898-0fd9-4317-94d7-1ca8208f2732">
</div>
</details>

<details>
  <summary><b>마이페이지 3 ( 관심목록 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/aecfd150-de30-45b3-ada3-48db7d5d16d2">
</div>
</details>

<details>
  <summary><b>마이페이지 4 ( 리뷰 관리 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/244cde14-0ada-4167-9216-36f690d7dec6">
</div>

<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/87baad15-c3d6-4aee-b32d-295d6a24be1b">
</div>
</details>

<details>
  <summary><b>마이페이지 5 ( 1:1문의 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/b6c37c69-90fe-4924-a330-54ee31301cc1">
</div>

<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/efc5b7fc-28a2-4e00-9cbc-9c85304011ff">
</div>

<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/60194b4f-d2df-4d32-8613-6cc73232bd8d">
</div>
</details>



## 💻 코드

<details>
  <summary><b>UsersDTO.java ( 회원정보 수정 )</b></summary>
<div markdown="1">     
  
```java
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
@Entity
@Table(name = "users")
public class UsersDTO {
    @Id
    @Column(name = "email", length = 255)
    private String email;

    @Column(length = 10, nullable = false)
    private String provider;

    @Column(length = 100, nullable = false)
    private String password;

    @Column(length = 50)
    private String name;

    @Column(length = 15, nullable = false)
    private String nickname;

    @Column
    private LocalDate birthday;

    @Column(length = 255, nullable = false)
    private String profileImage;

    @Column(name = "joined_at", nullable = false, columnDefinition = "TIMESTAMP DEFAULT CURRENT_TIMESTAMP")
    private LocalDateTime joinedAt;

    @Column(length = 255)
    private String adminMemo;

}
```

</div>
</details>


<details>
  <summary><b>UserRepository.java</b></summary>
<div markdown="1">     
  
```java
public interface UserRepository extends JpaRepository<UsersDTO, String> {

	@Modifying
	@Transactional
	@Query(value = "insert into users(email, provider, password, name, nickname, birthday, profileImage) values(:email, :provider, :password, :name, :nickname, :birthday, :profileImage)", nativeQuery = true)
	void insertUserPetopia(String email, String provider, String password, String name, String nickname,
			LocalDate birthday, String profileImage);

	@Modifying
	@Transactional
	@Query(value = "insert into users(email, provider, password, nickname, profileImage) values(:email, :provider, :password, :nickname, :profileImage)", nativeQuery = true)
	void insertUserKakao(String email, String provider, String password, String nickname, String profileImage);

	@Modifying
	@Transactional
	@Query(value = "insert into users(email, provider, password, name, nickname, profileImage) values(:email, :provider, :password, :name, :nickname, :profileImage)", nativeQuery = true)
	void insertUserNaver(String email, String provider, String password, String name, String nickname,
			String profileImage);

	UsersDTO findByEmailAndPassword(String email, String password);

	List<UsersDTO> findByNameAndPasswordAndBirthday(String name, String password, LocalDate birthday);

	UsersDTO findByEmailAndNameAndBirthday(String email, String name, LocalDate birthday);

	@Modifying
	@Transactional
	@Query(value = "update users set name = :name, nickname = :nickname, password = :password where email = :email", nativeQuery = true)
	void updateUserInfo(String email, String name, String nickname, String password);

	@Modifying
	@Transactional
	@Query(value = "update users set nickname = :nickname where email = :email", nativeQuery = true)
	void updateNickname(String email, String nickname);
	
	@Modifying
	@Transactional
	@Query(value = "update users set profileImage = :profileImage where email = :email", nativeQuery = true)
	void updateProFileImg(String email, String profileImage);
	
	@Modifying
	@Transactional
	void deleteByEmail(String email);
}

```

</div>
</details>

<details>
  <summary><b>UserService.java</b></summary>
<div markdown="1">     
  
```java
@Service
public class UserService {

	private UserRepository repository;
	private BoardRepository boardRepository;
	private BoardImgRepository imgRepository;
	private TravelRepository travelRepository;
	private UserRecommendRepository userRecommendRepository;
	private UserInterestRepository userInterestRepository;
	private AdminReportRepository boardReportRepository;

	public UserService(UserRepository repository, BoardRepository boardRepository, BoardImgRepository imgRepository,
			TravelRepository travelRepository, UserRecommendRepository userRecommendRepository,
			UserInterestRepository userInterestRepository, AdminReportRepository boardReportRepository) {
		this.repository = repository;
		this.boardRepository = boardRepository;
		this.imgRepository = imgRepository;
		this.travelRepository = travelRepository;
		this.userRecommendRepository = userRecommendRepository;
		this.userInterestRepository = userInterestRepository;
		this.boardReportRepository = boardReportRepository;
	}

	public void insertUserPetopia(String email, String provider, String password, String name, String nickname,
			LocalDate birthday, String profileImage) {
		repository.insertUserPetopia(email, provider, password, name, nickname, birthday, profileImage);

	}

	public void insertUserKakao(String email, String provider, String password, String nickname, String profileImage) {
		repository.insertUserKakao(email, provider, password, nickname, profileImage);

	}

	public void insertUserNaver(String email, String provider, String password, String name, String nickname,
			String profileImage) {
		repository.insertUserNaver(email, provider, password, name, nickname, profileImage);

	}

	public UsersDTO getUserPetopia(String email, String password) {
		return repository.findByEmailAndPassword(email, password);
	}

	public UsersDTO getUserInfo(String email) {
		return repository.findById(email).orElse(null);
	}

	public List<UsersDTO> findUserEmail(String name, String password, LocalDate birthday) {
		return repository.findByNameAndPasswordAndBirthday(name, password, birthday);
	}

	public UsersDTO findUserPassword(String email, String name, LocalDate birthday) {
		return repository.findByEmailAndNameAndBirthday(email, name, birthday);
	}

	public void updateUserInfo(String email, String name, String nickname, String password) {
		repository.updateUserInfo(email, name, nickname, password);
	}
	
	// 닉네임 변경
	public void updateNickname(String email, String nickname) {
		repository.updateNickname(email, nickname);
	}
	
	// 프로필사진 변경
	public void updateProFileImg(String email, String uploadfiles) {
		repository.updateProFileImg(email, uploadfiles);
	}
	
	// 회원탈퇴
	@Transactional
	public void deleteUserInfo(String email) {
		repository.deleteByEmail(email);
	}

}

```

</div>
</details>

<details>
  <summary><b>UserController.java</b></summary>
<div markdown="1">     
  
```java
@RestController
@RequestMapping("/user")
public class UserController {

	private UserService userService;
	private BoardService boardService;
	private AdminReportService boardReportService;
	private UserInterestService userInterestService;
	private UserRecommendService userRecommendService;
	private InquiryServiceImpl inquiryService;
	private ReviewServiceImpl reviewService;
	private MapReviewServiceImpl mapReviewService;

	private ReviewImgRepository reviewImgRepository;

	public UserController(UserService userService, BoardService boardService, AdminReportService boardReportService,
			UserInterestService userInterestService, UserRecommendService userRecommendService,
			InquiryServiceImpl inquiryService, ReviewServiceImpl reviewService, MapReviewServiceImpl mapReviewService,
			ReviewImgRepository reviewImgRepository) {
		super();
		this.userService = userService;
		this.boardService = boardService;
		this.boardReportService = boardReportService;
		this.userInterestService = userInterestService;
		this.userRecommendService = userRecommendService;
		this.inquiryService = inquiryService;
		this.reviewService = reviewService;
		this.mapReviewService = mapReviewService;

		this.reviewImgRepository = reviewImgRepository;
	}

	@RequestMapping("/signuppetopia")
	public void insertUserPetopia(@RequestBody UsersDTO users) {
		userService.insertUserPetopia(users.getEmail(), users.getProvider(), users.getPassword(), users.getName(),
				users.getNickname(), users.getBirthday(), users.getProfileImage());

	}

	@RequestMapping("/signupkakao")
	public void insertUserKakao(@RequestBody UsersDTO users) {
		userService.insertUserKakao(users.getEmail(), users.getProvider(), users.getPassword(), users.getNickname(),
				users.getProfileImage());
	}

	@RequestMapping("/signupnaver")
	public void insertUserNaver(@RequestBody UsersDTO users) {
		userService.insertUserNaver(users.getEmail(), users.getProvider(), users.getPassword(), users.getName(),
				users.getNickname(), users.getProfileImage());
	}

	@RequestMapping("/getuserpetopia")
	public UsersDTO getUser(@RequestBody UsersDTO users) {
		return userService.getUserPetopia(users.getEmail(), users.getPassword());
	}

	@RequestMapping("/getuserinfo")
	public UsersDTO getUserInfo(@RequestBody UsersDTO users) {
		return userService.getUserInfo(users.getEmail());
	}

	@RequestMapping("/findemail")
	public List<UsersDTO> findUserEmail(@RequestBody UsersDTO users) {
		return userService.findUserEmail(users.getName(), users.getPassword(), users.getBirthday());
	}

	@RequestMapping("/findpassword")
	public UsersDTO findUserPassword(@RequestBody UsersDTO users) {
		return userService.findUserPassword(users.getEmail(), users.getName(), users.getBirthday());
	}

	@RequestMapping("/updateuserinfo")
	public void updateUserInfo(@RequestBody UsersDTO users) {
		userService.updateUserInfo(users.getEmail(), users.getName(), users.getNickname(), users.getPassword());
	}

	// 닉네임 변경
	@RequestMapping("/updatenickname")
	public void updateNickname(@RequestBody UsersDTO users) {
		userService.updateNickname(users.getEmail(), users.getNickname());
	}

	// 프로필사진 변경
	@ResponseBody
	@RequestMapping("/updateprofileimg")
	public void updateProFileImg(@RequestParam MultipartFile[] uploadfiles,@RequestParam("email") String email) throws IOException {
		String thumbnail = UUID.randomUUID().toString().replaceAll("-", "") + ".jpg";
		for (MultipartFile file : uploadfiles) {
			if (!file.isEmpty()) {
				File storedFilename = new File(thumbnail);
//				File storedFilename = new File(UUID.randomUUID().toString());
				file.transferTo(storedFilename);
				userService.updateProFileImg(email, storedFilename.toString());
			}
		}
	}

	// 계정 삭제
	@Transactional
	@RequestMapping("/withdrawal")
	public void deleteUserInfo(@RequestBody UsersDTO users) {
		// 작성한 게시글 리스트
		List<BoardDTO> boardDTOList = boardService.getByAuthor_email(users.getEmail());
		for (BoardDTO boardDTO : boardDTOList) {

			// 작성한 게시글당 신고 리스트
			List<AdminReportDTO> boardReportDTOList = boardReportService
					.getByReporter_email(boardDTO.getAuthor().getEmail());
			for (AdminReportDTO boardReportDTO : boardReportDTOList) {
				boardReportService.deleteByEmail(boardReportDTO.getReporter().getEmail());
			}
			boardService.deleteBoard(boardDTO.getId());
		}

		// 신고 삭제
		boardReportService.deleteByReporter_email(users.getEmail());

		// 작성한 리뷰 이미지 삭제, 다른 계정의 신고 삭제, 리뷰 삭제
		List<MapReviewDTO> mapReviewDTOList1 = reviewService.findByWriter(users.getEmail());
		for (MapReviewDTO mapreviewDTO : mapReviewDTOList1) {
			reviewImgRepository.deleteAllByReview(mapreviewDTO);
			boardReportService.deleteByReview_id(mapreviewDTO.getId());
			mapReviewService.deleteById(mapreviewDTO.getId());
		}

		String user_email = users.getEmail();
		// 계정이 report 한 게시글의 신고 숫자 감소 로직 + report 데이터 삭제
		List<AdminReportDTO> boardReportDTOList = boardReportService.getByReporter_email(users.getEmail());
		for (AdminReportDTO boardReportDTO : boardReportDTOList) {
			if (boardReportDTO.getPost() != null) {
				boardService.deleteReportBoard(boardReportDTO.getPost().getId());
			}
			if (boardReportDTO.getReview() != null) {
				mapReviewService.deleteReportReview(boardReportDTO.getReview().getId());
			}
		}
		boardReportService.deleteByReporter_email(users.getEmail());

		// 계정이 recommend 한 게시글의 추천 숫자 감소 로직 + recommend 데이터 삭제
		List<UserRecommendDTO> userRecommendDTOList = userRecommendService.findAllByUser_email(users.getEmail());
		for (UserRecommendDTO recommend : userRecommendDTOList) {
			boardService.deleteRecommend(recommend.getPost().getId());
		}
		userRecommendService.deleteAllByUser_email(users.getEmail());

		// 계정이 interest 한 게시글의 좋아요 숫자 감소 로직 + interest 데이터 삭제
		List<UserInterestDTO> userInterestDTOList = userInterestService.findAllByUser_email(users.getEmail());
		for (UserInterestDTO interest : userInterestDTOList) {
			boardService.deleteInterest(interest.getPost().getId());
		}

		userInterestService.deleteByUser_email(user_email);
		inquiryService.deleteByUser_email(user_email);

		userService.deleteUserInfo(users.getEmail());
	}

}

```

</div>
</details>


<details>
  <summary><b>UserInterestDTO.java ( 관심목록 )</b></summary>
<div markdown="1">

```java
@Getter
@Setter
@Entity
@Table(name = "interests")
public class UserInterestDTO {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne
    @JoinColumn(name = "user_email", referencedColumnName = "email", foreignKey = @ForeignKey(name = "FK_interests_user_email"))
    private UsersDTO user;

    @ManyToOne
    @JoinColumn(name = "post_id", referencedColumnName = "id", foreignKey = @ForeignKey(name = "FK_interests_post_id"))
    private BoardDTO post;

    @Column(name = "clicked_at", nullable = false, columnDefinition = "TIMESTAMP DEFAULT CURRENT_TIMESTAMP")
    private LocalDateTime clickedAt;

    @Transient
    private String email;

}
```

</div>
</details>


<details>
  <summary><b>UserInterestRepository.java</b></summary>
<div markdown="1">     
  
```java
public interface UserInterestRepository extends JpaRepository<UserInterestDTO, Long> {

	public Boolean existsByPost_idAndUser_email(Long post_id, String user_email);

	public void deleteByPost_idAndUser_email(Long post_id, String user_email);

	public void deleteByPost_id(Long id);

	public int deleteByUser_email(String user_email);

	public List<UserInterestDTO> findAllByUser_email(String user_email);

	public List<UserInterestDTO> findByUser(UsersDTO userdto);

}
```

</div>
</details>


<details>
  <summary><b>UserInterestService.java</b></summary>
<div markdown="1">     
  
```java
@Service
public class UserInterestService {

	private UserInterestRepository repository;
	private BoardRepository boardRepository;
	private UserRepository userRepository;

	public UserInterestService(UserInterestRepository repository, BoardRepository boardRepository,
			UserRepository userRepository) {
		this.repository = repository;
		this.boardRepository = boardRepository;
		this.userRepository = userRepository;
	}

	// 검사
	public Boolean selectInterest(Long post_id, String user_email) {
		return repository.existsByPost_idAndUser_email(Long.valueOf(post_id), user_email);
	}

	// 추천
	public void insertInterest(BoardDTO post_id, UsersDTO user_email) {
		UserInterestDTO InterestDTO = new UserInterestDTO();
		InterestDTO.setPost(post_id);
		InterestDTO.setUser(user_email);
		InterestDTO.setClickedAt(LocalDateTime.now());
		boardRepository.updateInterest(post_id.getId());
		repository.save(InterestDTO);
	}

	// 해제
	@Transactional
	public void deleteInterest(BoardDTO post_id, UsersDTO user_email) {
		boardRepository.deleteInterest(post_id.getId());
		repository.deleteByPost_idAndUser_email(post_id.getId(), user_email.getEmail());
	}

	@Transactional
	public int deleteByUser_email(String user_email) {
		return repository.deleteByUser_email(user_email);

	}

	public List<UserInterestDTO> findAllByUser_email(String user_email) {
		return repository.findAllByUser_email(user_email);
	}

	// 관심목록 리스트
	public List<BoardDTO> getInterestList(String email) {

		Optional<UsersDTO> optionaldto = userRepository.findById(email);
		UsersDTO userdto = new UsersDTO();
		if (optionaldto.isPresent()) {
			userdto = optionaldto.get();
		}

		List<BoardDTO> boardDTO = new ArrayList<>();
		List<UserInterestDTO> dto = repository.findByUser(userdto);

		Optional<BoardDTO> odto;
		BoardDTO bdto = null;

		System.out.println("데이터 값 : " + dto.get(0).getId());

		for (int i = 0; i < dto.size(); i++) {
			// odto = boardRepository.findById(dto.get(i).getId());
			odto = boardRepository.findById(dto.get(i).getPost().getId());

			if (odto.isPresent()) {
				bdto = odto.get();
				boardDTO.add(bdto);
			}
		}

		return boardDTO;
	}
}

```

</div>
</details>


<details>
  <summary><b>UserInterestController.java</b></summary>
<div markdown="1">     
  
```java
@RestController
@RequestMapping("/interest")
public class UserInterestController {

	private UserInterestService service;

	public UserInterestController(UserInterestService service) {
		this.service = service;
	}

	// 검사
	@PostMapping("/confirmlike")
	public Boolean selectInterest(@RequestBody UserInterestDTO interest) {
		return service.selectInterest(interest.getPost().getId(), interest.getUser().getEmail());
	}

	// 추천
	@PostMapping("/upperlike")
	public void insertInterest(@RequestBody UserInterestDTO interest) {
		service.insertInterest(interest.getPost(), interest.getUser());
	}

	// 해제
	@PostMapping("/lowerlike")
	public void deleteInterest(@RequestBody UserInterestDTO interest) {
		service.deleteInterest(interest.getPost(), interest.getUser());
	}

	// 관심목록 리스트
	@GetMapping("/list")
	public List<BoardDTO> getInterestList(@RequestParam("email") String email) {
		return service.getInterestList(email);
	}

}
```

</div>
</details>


<details>
  <summary><b>ReviewRepository.java ( 리뷰 관리 )</b></summary>
<div markdown="1">     
  
```java
public interface ReviewRepository extends JpaRepository<MapReviewDTO, Long> {
	
	List<MapReviewDTO> findByWriterOrderByUpdatedAtDesc(UsersDTO writer);
	
	@Modifying
	@Transactional
    @Query(value = "delete from reviews where id IN :id", nativeQuery = true)
    void deleteById(@Param("id") List<Long> id);
	
	void deleteByWriter_email(String writer_email);

}

```

</div>
</details>

<details>
  <summary><b>ReviewService.java</b></summary>
<div markdown="1">     
  
```java

public interface ReviewService {
	
	List<MapReviewDTO> findByWriter(String writer);
	
	void deleteById(List<Long> id);

}
```

</div>
</details>

<details>
  <summary><b>ReviewServiceImpl.java</b></summary>
<div markdown="1">     
  
```java
@Service
public class ReviewServiceImpl implements ReviewService {

	private ReviewRepository reviewRepository;

	private UserRepository userRepository;

	private MapReviewRepository mapReviewRepository;

	private ReviewImgRepository reviewImgRepository;

	private AdminReportRepository boardReportRepository;

	public ReviewServiceImpl(ReviewRepository reviewRepository, UserRepository userRepository,
			MapReviewRepository mapReviewRepository, ReviewImgRepository reviewImgRepository,
			AdminReportRepository boardReportRepository) {
		this.reviewRepository = reviewRepository;
		this.userRepository = userRepository;
		this.mapReviewRepository = mapReviewRepository;
		this.reviewImgRepository = reviewImgRepository;
		this.boardReportRepository = boardReportRepository;
	}

	@Override
	@Transactional
	public void deleteById(List<Long> id) {
		MapReviewDTO reviewdto = new MapReviewDTO();
		Optional<MapReviewDTO> dto;
		for (int i = 0; i < id.size(); i++) {
			dto = mapReviewRepository.findById(id.get(i));
			if (dto.isPresent()) {
				reviewdto = dto.get();
				reviewImgRepository.deleteAllByReview(reviewdto);
			}
		}
		boardReportRepository.deleteByReview_id(id.get(0));
		reviewRepository.deleteById(id);
	}

	@Override
	public List<MapReviewDTO> findByWriter(String writer) {
		Optional<UsersDTO> optionaldto = userRepository.findById(writer);
		UsersDTO dto = new UsersDTO();
		if (optionaldto.isPresent()) {
			dto = optionaldto.get();
		} else {
			System.out.println("이메일이 존재하지 않음");
		}
		return reviewRepository.findByWriterOrderByUpdatedAtDesc(dto);
	}

	public void deleteByWriter_email(String user_email) {
		String writer_email = user_email;
		reviewRepository.deleteByWriter_email(writer_email);
		
	}


}
```

</div>
</details>

<details>
  <summary><b>ReviewController.java</b></summary>
<div markdown="1">     
  
```java
@RestController
public class ReviewController {

	private ReviewServiceImpl reviewServiceImpl;

	public ReviewController(ReviewServiceImpl reviewServiceImpl) {
		this.reviewServiceImpl = reviewServiceImpl;
	}

	@RequestMapping("/myreviewdelete")
	public void deleteInquiry(@RequestBody List<Long> id) {
		reviewServiceImpl.deleteById(id);
	}
	
	@RequestMapping("/myreviewlist")
	public List<MapReviewDTO> getinquirylist(@RequestParam String writer) {
		return reviewServiceImpl.findByWriter(writer);
	}

}
```

</div>
</details>


<details>
  <summary><b>InquiryDTO.java ( 1:1 문의 )</b></summary>
<div markdown="1">     
  
```java
@Getter
@Setter
@Entity
@Table(name = "inquiries")
public class InquiryDTO {

	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	@Column(name = "id")
	private Long id;

	@ManyToOne
	@JoinColumn(name = "user_email", referencedColumnName = "email", foreignKey = @ForeignKey(name = "FK_inquiries_user_email"))
	private UsersDTO user;

	@Column(name = "title", nullable = false)
	private String title;

	@Column(name = "content", nullable = false,length = 500)
	private String content;

	@Column(name = "answer_content",length = 1000)
	private String answerContent;

	@Column(name = "upload_date", nullable = false)
	private LocalDateTime uploadDate;

	@Enumerated(EnumType.STRING)
	@Column(name = "answer_status", nullable = false)
	private InquiryAnswerStatus answer_status;

	@Column(name = "report_date")
	private LocalDateTime reportDate;

	@Transient
	private String username;

	public enum InquiryAnswerStatus {
		PENDING, ANSWERED
	}

}
```

</div>
</details>


<details>
  <summary><b>InquiryRepository.java</b></summary>
<div markdown="1">     
  
```java
public interface InquiryRepository extends JpaRepository<InquiryDTO, Long> {

	List<InquiryDTO> findByUser(UsersDTO user);

	void deleteByUser_email(String user_email);

	int countByUserEmail(String UserEmail);
}

```

</div>
</details>


<details>
  <summary><b>InquiryService.java</b></summary>
<div markdown="1">     
  
```java
public interface InquiryService {
	void insertinquiry(InquiryDTO inquiryDTO);
	
	List<InquiryDTO> inquiryList(String user);

	public void inquiryDelete(InquiryDTO inquiryDTO);

	public InquiryDTO inquiryModify(InquiryDTO inquiryDTO);

	List<InquiryDTO> inquiryListAll();

	public InquiryDTO insertAnswer(InquiryDTO inquiryDTO);
	
	public InquiryDTO updateAnswer(InquiryDTO inquiryDTO);
	
	public InquiryDTO inquiryAnswerDelete(InquiryDTO inquiryDTO);
	
	int countByUserEmail(String UserEmail);
}
```

</div>
</details>


<details>
  <summary><b>InquiryServiceImpl.java</b></summary>
<div markdown="1">     
  
```java
@Service
public class InquiryServiceImpl implements InquiryService {

	private InquiryRepository inquiryRepository;

	private UserRepository userRepository;

	public InquiryServiceImpl(InquiryRepository inquiryRepository, UserRepository userRepository) {
		this.inquiryRepository = inquiryRepository;
		this.userRepository = userRepository;
	}

	@Override
	public void insertinquiry(InquiryDTO inquiryDTO) {

		UsersDTO dto = new UsersDTO();
		Optional<UsersDTO> userdto = userRepository.findById(inquiryDTO.getUsername());
		if (userdto.isPresent()) {
			dto = userdto.get();
		}

		inquiryDTO.setUploadDate(LocalDateTime.now());
		inquiryDTO.setUser(dto);
		inquiryRepository.save(inquiryDTO);
	}

	@Override
	public List<InquiryDTO> inquiryList(String user) {
		Optional<UsersDTO> optionaldto = userRepository.findById(user);
		UsersDTO dto = new UsersDTO();
		if (optionaldto.isPresent()) {
			dto = optionaldto.get();
		} else {
			System.out.println("이메일이 존재하지 않음");
		}
		return inquiryRepository.findByUser(dto);
	}

	@Override
	public void inquiryDelete(InquiryDTO inquiryDTO) {
		inquiryRepository.delete(inquiryDTO);
	}

	@Override
	public InquiryDTO inquiryModify(InquiryDTO inquiryDTO) {
		UsersDTO dto = new UsersDTO();
		Optional<UsersDTO> userdto = userRepository.findById(inquiryDTO.getUsername());
		if (userdto.isPresent()) {
			dto = userdto.get();
		}
		inquiryDTO.setUploadDate(LocalDateTime.now());
		inquiryDTO.setUser(dto);
		return inquiryRepository.save(inquiryDTO);
	}

	@Override
	public List<InquiryDTO> inquiryListAll() {
		return inquiryRepository.findAll();
	}

	@Override
	public InquiryDTO insertAnswer(InquiryDTO inquiryDTO) {
		InquiryDTO dto = new InquiryDTO();
		Optional<InquiryDTO> Optionaldto = inquiryRepository.findById(inquiryDTO.getId());
		if (Optionaldto.isPresent()) {
			dto = Optionaldto.get();
			dto.setAnswer_status(inquiryDTO.getAnswer_status());
			dto.setAnswerContent(inquiryDTO.getAnswerContent());
			dto.setReportDate(LocalDateTime.now());
		} else {
			System.out.println("에러발생");
		}

		return inquiryRepository.save(dto);
	}

	@Override
	public InquiryDTO updateAnswer(InquiryDTO inquiryDTO) {
		InquiryDTO dto = new InquiryDTO();
		Optional<InquiryDTO> Optionaldto = inquiryRepository.findById(inquiryDTO.getId());
		if (Optionaldto.isPresent()) {
			dto = Optionaldto.get();
			dto.setAnswerContent(inquiryDTO.getAnswerContent());
			dto.setReportDate(LocalDateTime.now());
		} else {
			System.out.println("에러발생");
		}

		return inquiryRepository.save(dto);
	}

	@Override
	public InquiryDTO inquiryAnswerDelete(InquiryDTO inquiryDTO) {
		InquiryDTO dto = new InquiryDTO();
		Optional<InquiryDTO> Optionaldto = inquiryRepository.findById(inquiryDTO.getId());
		if (Optionaldto.isPresent()) {
			dto = Optionaldto.get();
			dto.setAnswerContent(null);
			dto.setAnswer_status(inquiryDTO.getAnswer_status());
			dto.setReportDate(null);
		} else {
			System.out.println("에러발생");
		}
		return inquiryRepository.save(dto);
	}

	public void deleteByUser_email(String user_email) {
		inquiryRepository.deleteByUser_email(user_email);

	}

	@Override
	public int countByUserEmail(String UserEmail) {

		return inquiryRepository.countByUserEmail(UserEmail);
	}

}
```

</div>
</details>


<details>
  <summary><b>InquiryController.java</b></summary>
<div markdown="1">     
  
```java
@RestController
public class InquiryController {

	private InquiryServiceImpl inquiryServiceImpl;


	public InquiryController(InquiryServiceImpl inquiryServiceImpl) {
		this.inquiryServiceImpl = inquiryServiceImpl;
	}

	@RequestMapping("/inquirywrite")
	public void insertinquiry(@RequestBody InquiryDTO inquiryDTO) {
		inquiryServiceImpl.insertinquiry(inquiryDTO);
	}
	
	@RequestMapping("/inquirylist")
	public List<InquiryDTO> getinquirylist(@RequestParam String user) {
		return inquiryServiceImpl.inquiryList(user);
	}

	@RequestMapping("/inquirydelete")
	public void deleteInquiry(@RequestBody InquiryDTO inquiryDTO) {
		inquiryServiceImpl.inquiryDelete(inquiryDTO);
	}

	@RequestMapping("/inquiryupdate")
	public InquiryDTO updateInquiry(@RequestBody InquiryDTO inquiryDTO) {
		return inquiryServiceImpl.inquiryModify(inquiryDTO);
	}

	@RequestMapping("/inquiryadminlist")
	public List<InquiryDTO> inquirylistall() {
		return inquiryServiceImpl.inquiryListAll();
	}

	@RequestMapping("/inquiryanswer")
	public InquiryDTO insertAnswer(@RequestBody InquiryDTO inquiryDTO) {
		return inquiryServiceImpl.insertAnswer(inquiryDTO);
	}

	@RequestMapping("/inquiryUpdateAnswer")
	public InquiryDTO updateAnswer(@RequestBody InquiryDTO inquiryDTO) {
		return inquiryServiceImpl.updateAnswer(inquiryDTO);
	}

	@RequestMapping("/inquiryAnswerDelete")
	public InquiryDTO inquiryAnswerDelete(@RequestBody InquiryDTO inquiryDTO) {
		return inquiryServiceImpl.inquiryAnswerDelete(inquiryDTO);
	}
	
	@RequestMapping("/inquiryCount")
	public int inquiryCountByWriterEmail(@RequestParam("email") String email) {
		return inquiryServiceImpl.countByUserEmail(email);
	}

}

```

</div>
</details>
