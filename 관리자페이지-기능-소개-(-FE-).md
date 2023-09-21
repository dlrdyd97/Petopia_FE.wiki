## ✔️ 관리자페이지
* 신고 처리 ( 신고 처리된 게시글 , 리뷰는 사이트에서 보이지 않음 )
* 1:1 문의 답변 CRUD


## 📷 사진
<details>
  <summary><b>관리자페이지 1 ( 신고관리 )</b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/a2343886-4d03-499d-b995-0017aa3b9805">
</div>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/ba33ffc5-c3bf-4735-81be-919d5dc4edec">
</div>
</details>
<details>
  <summary><b>관리자페이지 2 ( 1:1 문의 답변 )</b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/2f3197e2-3c14-43c6-8c1f-6223bc11eac1">
</div>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/be82470d-17b9-48b5-81b7-33dd8592fffb">
</div>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/b9834bd9-35d6-4e05-9a7d-7712d12bd4a7">
</div>
</details>



## 💻 코드
<details>
  <summary><b>AdminReportDTO.java ( 신고처리 )</b></summary>
<div markdown="1">

```java
@Getter
@Setter
@Entity
@Table(name = "post_reports")
public class AdminReportDTO {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne
    @JoinColumn(name = "post_id", referencedColumnName = "id", foreignKey = @ForeignKey(name = "FK_post_reports_post_id"))
    private BoardDTO post;
    
    @ManyToOne
    @JoinColumn(name = "map_review_id", referencedColumnName = "id", foreignKey = @ForeignKey(name = "FK_post_reports_map_review_id"))
    private MapReviewDTO review;

    @Column(name = "report_date", nullable = false, columnDefinition = "TIMESTAMP DEFAULT CURRENT_TIMESTAMP")
    private LocalDateTime reportDate;

    @ManyToOne
    @JoinColumn(name = "reporter_email", referencedColumnName = "email", foreignKey = @ForeignKey(name = "FK_post_reports_reporter_email"))
    private UsersDTO reporter;

    @Enumerated(EnumType.STRING)
    @Column(name = "reason")
    private ReportReason reason;

    @Column(name = "other_reason")
    private String otherReason;

    @Enumerated(EnumType.STRING)
    @Column(name = "processing_status")
    private ProcessingStatus processingStatus;

    public enum ReportReason {
        DISGUST,
        ADVERTISEMENT,
        INAPPROPRIATE_NICKNAME,
        COPYRIGHT,
        OTHER
    }

    public enum ProcessingStatus {
        PROCEEDING,
        PROGRESS_COMPLETE
    }
}

```

</div>
</details>


<details>
  <summary><b>AdminReportRepository.java</b></summary>
<div markdown="1">

```java
public interface AdminReportRepository extends JpaRepository<AdminReportDTO, Long>{

	List<AdminReportDTO> findAllByOrderByPostIdAscReportDateDesc();
	
	List<AdminReportDTO> findAllByOrderByReportDateDesc();
	
	List<AdminReportDTO> findByReviewIsNullOrderByReportDateDesc();
	
	List<AdminReportDTO> findByPostIsNullOrderByReportDateDesc();
	
	@Modifying
	@Transactional
	@Query(value="update post_reports set processing_status = :status where id = :id", nativeQuery=true)
	void updateBoardReport(Long id, String status);

	public void deleteByPost_id(Long post_id);
	
	public void deleteByReview_id(Long review_id);

	void deleteByReporter_email(String reporter_email);

	// 게시글 삭제를 위한 리포트 리스트 get
	List<AdminReportDTO> getByReporter_email(String reporter_email);

	List<AdminReportDTO> findAllByReporter_email(String reporter_email);

	//void deleteAllByMap_review_id(Long map_review_id);

	void deleteAllByReporter_email(String email);
	
}

```

</div>
</details>


<details>
  <summary><b>AdminReportService.java</b></summary>
<div markdown="1">

```java
@Service
public class AdminReportService {

	private AdminReportRepository repository;
	private BoardRepository boardRepository;
	private MapReviewRepository mapReviewRepository;

	public AdminReportService(AdminReportRepository repository, BoardRepository boardRepository,
			MapReviewRepository mapReviewRepository) {
		this.repository = repository;
		this.boardRepository = boardRepository;
		this.mapReviewRepository = mapReviewRepository;
	}

	public void insertBoardReport(BoardDTO board, UsersDTO user, ReportReason reportReason, String otherReason,
			ProcessingStatus status) {
		AdminReportDTO boardReportDTO = new AdminReportDTO();
		boardReportDTO.setPost(board);
		boardReportDTO.setReportDate(LocalDateTime.now());
		boardReportDTO.setReporter(user);
		boardReportDTO.setReason(reportReason);
		boardReportDTO.setOtherReason(otherReason);
		boardReportDTO.setProcessingStatus(status);
		repository.save(boardReportDTO);
		boardRepository.reportBoard(board.getId());
	}

	public void insertReviewReport(MapReviewDTO review, UsersDTO user, ReportReason reportReason, String otherReason,
			ProcessingStatus status) {
		AdminReportDTO boardReportDTO = new AdminReportDTO();
		boardReportDTO.setReview(review);
		boardReportDTO.setReportDate(LocalDateTime.now());
		boardReportDTO.setReporter(user);
		boardReportDTO.setReason(reportReason);
		boardReportDTO.setOtherReason(otherReason);
		boardReportDTO.setProcessingStatus(status);
		repository.save(boardReportDTO);
		mapReviewRepository.reportReview(review.getId());
	}

	public List<AdminReportDTO> selectBoardReportlist(int num) {
//		return repository.findAllByOrderByPostIdAscReportDateDesc();
		if (num == 0) {
	        return repository.findByReviewIsNullOrderByReportDateDesc();
	    } else if (num == 1) {
	        return repository.findByPostIsNullOrderByReportDateDesc();
	    } else {
	        return Collections.emptyList(); 
	    }
	}

	public void updateBoardReport(Long id, ProcessingStatus status) {
		String temp = status.toString();
		repository.updateBoardReport(id, temp);
	}
	
	//삭제를 위한 리포트 리스트 get
	public List<AdminReportDTO> getByReporter_email(String email) {
		String reporter_email = email;
		return repository.getByReporter_email(reporter_email);
	}

	// 해당 계정이 리포트한 데이터 삭제
	public void deleteByEmail(String email) {
		
	}

	public void deleteAllByReporter_email(String email) {
		repository.deleteAllByReporter_email(email);
	}

	public void deleteByReporter_email(String reporter_email) {
		repository.deleteByReporter_email(reporter_email);
		
	}

	public List<AdminReportDTO> findAllByReporter_email(String user_email) {
		String reporter_email = user_email;
		return repository.findAllByReporter_email(reporter_email);
	}

	public void deleteByReview_id(Long id) {
		repository.deleteByReview_id(id);
		
	}

}

```

</div>
</details>


<details>
  <summary><b>AdminReportController.java</b></summary>
<div markdown="1">

```java
@RestController
@RequestMapping("/report")
public class AdminReportController {

	private AdminReportService service;
	
	public AdminReportController(AdminReportService service) {
		this.service = service;
	}
	
	@PostMapping("/boardreport")
    public void insertBoardReport(@RequestBody AdminReportDTO boardReportDTO) {
		service.insertBoardReport(boardReportDTO.getPost(), boardReportDTO.getReporter(), boardReportDTO.getReason(), boardReportDTO.getOtherReason(), boardReportDTO.getProcessingStatus());
    }
	
	@PostMapping("/reviewreport")
    public void insertReviewReport(@RequestBody AdminReportDTO boardReportDTO) {
		service.insertReviewReport(boardReportDTO.getReview(), boardReportDTO.getReporter(), boardReportDTO.getReason(), boardReportDTO.getOtherReason(), boardReportDTO.getProcessingStatus());
    }
	
	@GetMapping("/boardreportlist")
    public List<AdminReportDTO> selectBoardReportlist(@RequestParam("num") int num) {
		return service.selectBoardReportlist(num);
    }
	
	@PostMapping("/reportprogress")
    public void updateBoardReport(@RequestBody AdminReportDTO boardReportDTO) {
		service.updateBoardReport(boardReportDTO.getId(), boardReportDTO.getProcessingStatus());
    }
}

```

</div>
</details>


<details>
  <summary><b>AdminInquiryDTO.java ( 1:1 문의 답변 )</b></summary>
<div markdown="1">

```java
@Getter
@Setter
@Entity
@Table(name = "inquiry_management")
public class AdminInquiryDTO {
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	@Column(name = "id")
    private Long id;

    @OneToOne
    @JoinColumn(name = "inquiry_id", referencedColumnName = "id", foreignKey = @ForeignKey(name = "FK_inquiry_management_inquiry_id"))
    private InquiryDTO inquiry;

    @Column(name = "answer_content")
    private String answerContent;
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