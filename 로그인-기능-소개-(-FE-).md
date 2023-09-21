## ✔️ 리뷰
* DB값 검증
* ID찾기, PW찾기
* 로그인 시 쿠키 및 세션 생성
* 소셜로그인 기능


## 📷 사진
<details>
  <summary><b>로그인 1 ( 일반 로그인 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/cff36f2c-37d6-4ef1-b6d6-cf17e006f2df">
</div>
</details>

<details>
  <summary><b>로그인 2 ( 소셜 로그인 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/5619c5ca-ec50-4e41-bec6-0c919e84075a">
</div>
</details>



## 💻 코드
<details>
  <summary><b>UsersDTO.java</b></summary>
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

