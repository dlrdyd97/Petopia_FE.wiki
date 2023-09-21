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
  <summary><b>AdminMypage.js ( 관리자페이지 메인 )</b></summary>
<div markdown="1">

```javascript
import React, { useState } from "react";
import HeaderAdmin from "../Components/HeaderAdmin.js";
import Footer from "../Components/Footer.js";
import BgAdmin from "../Components/BgAdmin.js";
import { NavLink, useNavigate } from "react-router-dom";
import "../Styles/Adminpage.css";
import {
  FaUser,
  FaFlag,
  FaInfoCircle,
  FaChartBar,
  FaCheck,
  FaTimes,
  FaAngleRight,
  FaEdit,
} from "react-icons/fa";
import AdminSidebar from "../Components/Admin/AdminSidebar.js";

const AdminMypage = () => {
  const [nickname, setNickname] = useState("관리자");
  const [editingNickname, setEditingNickname] = useState(false);
  const [tempNickname, setTempNickname] = useState("");
  const [imageSrc, setImageSrc] = useState(null); // 이미지 미리보기 URL
  const defaultProfileImage = "/img/Default_profile.png"; // 기본 이미지 파일명
  const handleNicknameChange = (event) => {
    setTempNickname(event.target.value);
  };

  const handleEditClick = () => {
    setTempNickname(nickname);
    setEditingNickname(true);
  };

  const handleConfirmClick = () => {
    setNickname(tempNickname);
    setEditingNickname(false);
  };

  const handleCancelClick = () => {
    setEditingNickname(false);
  };

  const handleImageChange = (e) => {
    const file = e.target.files[0];
    if (file) {
      const reader = new FileReader();
      reader.onload = () => {
        setImageSrc(reader.result);
      };
      reader.readAsDataURL(file);
    }
  };

  const navigate = useNavigate();

  return (
    <>
      <BgAdmin />
      <main className="admin-main">
        <HeaderAdmin />

        <section className="admin-page">
          <AdminSidebar />
          {/* <div className="user-mypage-area">
            <div className="admin-profile">
              <div className="profile-image">
                <label htmlFor="profile-image-upload">
                  <img
                    src={imageSrc || defaultProfileImage}
                    alt="프로필 이미지"
                    className="profile-image-preview"
                  />
                </label>
                <input
                  type="file"
                  id="profile-image-upload"
                  accept="image/*"
                  onChange={handleImageChange}
                  style={{ display: "none" }}
                />
              </div>
              {editingNickname ? (
                <>
                  <input
                    type="text"
                    value={tempNickname}
                    onChange={handleNicknameChange}
                    className="user-nickname-edit"
                  />
                  <div className="edit-buttons">
                    <button className="edit-check" onClick={handleConfirmClick}>
                      <FaCheck className="edit-icon" />
                    </button>
                    <button className="edit-cancle" onClick={handleCancelClick}>
                      <FaTimes className="edit-icon" />
                    </button>
                  </div>
                </>
              ) : (
                <>
                  <div className="user-nickname">{nickname}</div>
                  <button
                    className="edit-nickname-button"
                    onClick={handleEditClick}
                  >
                    <FaEdit className="edit-icon" />
                  </button>
                </>
              )}
            </div>

            <div className="hr-line-container">
              <hr className="hr-line" />
            </div>

            <div className="user-category">
              <div className="category-item">
                관리자 글 <span className="category-count">3</span>
              </div>
              <div className="category-item">
                관리자 댓글 <span className="category-count">2</span>
              </div>
            </div>
          </div> */}
          {/* <div className="separationArea" />
          <div className="user-sections">
            <NavLink to="/adminuserlist" className="active-link">
              <div className="user-section">
                <div className="user-section-icon">
                  <FaUser className="user-info-icon" />
                </div>
                <div className="user-section-title">회원 관리</div>
                <div className="user-section-icon2">
                  <FaAngleRight className="user-info-icon2" />
                </div>
              </div>
            </NavLink>
            <NavLink to="/adminuserreport" className="active-link">
              <div className="user-section">
                <div className="user-section-icon">
                  <FaFlag className="user-info-icon" />
                </div>
                <div className="user-section-title">신고 관리</div>
                <div className="user-section-icon2">
                  <FaAngleRight className="user-info-icon2" />
                </div>
              </div>
            </NavLink>
            <NavLink to="/admininquiry" className="active-link">
              <div className="user-section">
                <div className="user-section-icon">
                  <FaInfoCircle className="user-info-icon" />
                </div>
                <div className="user-section-title">1:1 문의 관리</div>
                <div className="user-section-icon2">
                  <FaAngleRight className="user-info-icon2" />
                </div>
              </div>
            </NavLink>
            <NavLink to="/adminstatistics" className="active-link">
              <div className="user-section">
                <div className="user-section-icon">
                  <FaChartBar className="user-info-icon" />
                </div>
                <div className="user-section-title">통계</div>
                <div className="user-section-icon2">
                  <FaAngleRight className="user-info-icon2" />
                </div>
              </div>
            </NavLink>
          </div>
          <div className="separationArea" /> */}
          {/* <div className="user-mypage-area">
            <div class="button-wrapper">
              <div class="logout-button-wrapper">
                <button class="logout-button">로그아웃</button>
              </div>
            </div>
          </div> */}
        </section>
        <Footer />
      </main>
    </>
  );
};

export default AdminMypage;
```

</div>
</details>


<details>
  <summary><b>AdminSidebar.js ( 사이드바 )</b></summary>
<div markdown="1">

```javascript
import React, { useEffect, useState } from "react";
import { Navigation } from "react-minimal-side-navigation";
import "react-minimal-side-navigation/lib/ReactMinimalSideNavigation.css";
import styled from "styled-components";
import { FaUser, FaFlag, FaInfoCircle, FaChartBar } from "react-icons/fa";
import { IoIosMenu, IoIosArrowBack } from "react-icons/io";
import AdminInquiry from "./AdminInquiry";
import AdminUserList from "../../Pages/AdminUserList";
import AdminStatistics from "../../Pages/AdminStatistics";
import AdminUserReportBE from "../../Pages/AdminUserReportBE";
import "../../Styles/AdminSide.css";

const AdmimSlideContainer = styled.div`
  display: flex;
  position: relative;
`;

const AdminSide = styled.div`
  width: ${({ expanded }) => (expanded ? "240px" : "0px")};
  transition: width 0.3s ease;
  overflow: hidden;
  // background-color: #f5f5f5;
  border-right: ${({ expanded }) => (expanded ? "1px solid #ccc" : "none")};
  height: ${({ expanded }) => (expanded ? "auto" : "auto")};
  white-space: nowrap;
`;

const AdminContent = styled.div`
  flex: 1;
  overflow: auto; /* 스크롤 가능하도록 설정 */
`;

const AdminToggleButton = styled.button`
  position: absolute;
  top: ${({ expanded }) => (expanded ? "13px" : "0px")};
  left: ${({ expanded }) => (expanded ? "203px" : "0px")};
  transition: left 0.3s ease;
  width: ${({ expanded }) => (expanded ? "30px" : "40px")};
  height: ${({ expanded }) => (expanded ? "30px" : "40px")};
  border: ${({ expanded }) => (expanded ? "none" : "3px solid #bdbdbd")};
  border-radius: 7px;
  z-index: 999;
  display: flex;
  align-items: center;
  justify-content: center;

  &:hover {
    opacity: 0.5;
  }
`;

const ArrowBackIcon = styled(IoIosArrowBack)`
  color: #a4a4a4; /* 아이콘 색상 설정 */
  font-size: 20px; /* 아이콘 크기 설정 */
`;

const MenuIcon = styled(IoIosMenu)`
  color: #a4a4a4; /* 아이콘 색상 설정 */
  font-size: 30px; /* 아이콘 크기 설정 */
`;

const AdminSidebar = () => {
  const [expanded, setExpanded] = useState(true);
  const [selectedCategory, setSelectedCategory] = useState("/management");

  const handleToggle = () => {
    setExpanded(!expanded);
  };

  const handleSelectCategory = (itemId) => {
    setSelectedCategory(itemId);
  };

  let content;
  if (selectedCategory === "/management") {
    content = (
      <>
        <AdminUserList />
      </>
    );
  } else if (selectedCategory === "/report") {
    content = (
      <>
        <AdminUserReportBE />
      </>
    );
  } else if (selectedCategory === "/inquiry") {
    content = (
      <>
        <AdminInquiry />
      </>
    );
  } else if (selectedCategory === "/statistics") {
    content = (
      <>
        <AdminStatistics />
      </>
    );
  }

  return (
    <>
      <AdmimSlideContainer>
        <AdminSide expanded={expanded}>
          <div className="admin-side-header">관리자님 환영합니다</div>
          <hr className="admin-side-hr" />
          <Navigation
            // you can use your own router's api to get pathname
            activeItemId={selectedCategory}
            onSelect={({ itemId }) => {
              handleSelectCategory(itemId);
              // maybe push to the route
            }}
            items={[
              {
                title: "회원 관리",
                itemId: "/management",
                // elemBefore: () => <Icon name="users" />,
                elemBefore: () => (
                  <>
                    <div className="user-section-icon-side">
                      <FaUser className="user-info-icon" />
                    </div>
                  </>
                ),
              },
              {
                title: "신고 관리",
                itemId: "/report",
                elemBefore: () => (
                  <div className="user-section-icon-side">
                    <FaFlag className="user-info-icon" />
                  </div>
                ),
              },
              {
                title: "문의 관리",
                itemId: "/inquiry",
                elemBefore: () => (
                  <div className="user-section-icon-side">
                    <FaInfoCircle className="user-info-icon" />
                  </div>
                ),
              },
              {
                title: "통계",
                itemId: "/statistics",
                elemBefore: () => (
                  <div className="user-section-icon-side">
                    <FaChartBar className="user-info-icon" />
                  </div>
                ),
              },
            ]}
          />
        </AdminSide>
        <AdminContent>{content}</AdminContent>
        <AdminToggleButton expanded={expanded} onClick={handleToggle}>
          {expanded ? <ArrowBackIcon /> : <MenuIcon />}
        </AdminToggleButton>
      </AdmimSlideContainer>
    </>
  );
};

export default AdminSidebar;
```

</div>
</details>


<details>
  <summary><b>AdminUserReportBE.js ( 신고관리 ) </b></summary>
<div markdown="1">

```javascript
import React, { useEffect, useState, useCallback } from "react";
import HeaderAdmin from "../Components/HeaderAdmin.js";
import Footer from "../Components/Footer.js";
import BgAdmin from "../Components/BgAdmin.js";
import "../Styles/AdminUserReport.css";
import axios from "axios";
import { Link } from "react-router-dom";
import Form from "react-bootstrap/Form";
import AdminUserReportBoard from "../Components/Admin/AdminUserReportBoard.js";
import AdminUserReportReview from "../Components/Admin/AdminUserReportReview.js";

const AdminUserReportBE = () => {
  let progressReportsData = 0;
  let completeReportsData = 0;
  const [reports, setReports] = useState([]);
  const [what, setWhat] = useState(0);
  const [, updateState] = useState();
  const forceUpdate = useCallback(() => updateState({}), []);
  const [selectedReport, setSelectedReport] = useState(null);

  const handleReportProcessing = (reportid) => {
    axios
      .post("/report/reportprogress", {
        id: reportid,
        processingStatus: "PROGRESS_COMPLETE",
      })
      .then((res) => {
        setSelectedReport(null);
        forceUpdate();
        window.location.reload();
      });
  };

  const [totalReports, setTotalReports] = useState(null);
  const [progressReports, setProgressReports] = useState(null);
  const [completeReports, setCompleteReports] = useState(null);

  const [reportSelect, setReportSelect] = useState("0"); // 0 : 게시판 , 1 : 리뷰

  useEffect(() => {
    axios
      .get("/report/boardreportlist", {
        params: { num: reportSelect },
      })
      .then((res) => {
        setReports(res.data);
        setTotalReports(res.data.length);

        res.data.map((data) => {
          if (data.processingStatus === "PROCEEDING") progressReportsData++;
          else if (data.processingStatus === "PROGRESS_COMPLETE")
            completeReportsData++;
        });
        setProgressReports(progressReportsData);
        setCompleteReports(completeReportsData);
      });
  }, [
    completeReportsData,
    progressReportsData,
    setSelectedReport,
    reportSelect,
  ]);

  return (
    <>
      {/* <BgAdmin />

      <main className="admin-main">
        <HeaderAdmin />
        <section className="admin-page"> */}
      <div className="report-container">
        <div className="userlist-title">
          <h4>신고 관리</h4>
        </div>
        {/* <div className="hr-line-container">
        <hr className="hr-line" />
      </div> */}
        <br />
        <div className="report-category">
          <div className="report-category-item">
            전체 신고 <span className="category-count">{totalReports}</span>
          </div>
          <div className="report-category-item">
            신고 대기 <span className="category-count">{progressReports}</span>
          </div>
          <div className="report-category-item">
            처리 완료 <span className="category-count">{completeReports}</span>
          </div>
        </div>
        <div className="separationArea" />
        <div className="userlist-title">
          <p>신고 리스트</p>
        </div>

        <div className="report-select-container">
          <Form.Select
            className="report-select"
            aria-label="Default select example"
            size="sm"
            onChange={(e) => {
              setReportSelect(e.target.value);
            }}
          >
            <option value="0">게시판</option>
            <option value="1">리뷰</option>
          </Form.Select>
        </div>
        {reportSelect === "0" ? (
          <AdminUserReportBoard
            reports={reports}
            setSelectedReport={setSelectedReport}
            selectedReport={selectedReport}
            handleReportProcessing={handleReportProcessing}
          />
        ) : (
          <AdminUserReportReview
            totalReports={totalReports}
            progressReports={progressReports}
            completeReports={completeReports}
            setReportSelect={setReportSelect}
            reports={reports}
            setSelectedReport={setSelectedReport}
            selectedReport={selectedReport}
            handleReportProcessing={handleReportProcessing}
            reportSelect={reportSelect}
          />
        )}
        {/* </section>
        <Footer />
      </main> */}
      </div>
    </>
  );
};

export default AdminUserReportBE;
```

</div>
</details>


<details>
  <summary><b>AdminUserReportBoard.js ( 게시글 신고관리 ) </b></summary>
<div markdown="1">

```javascript
import React, { useEffect, useRef, useState } from "react";
import Form from "react-bootstrap/Form";
import { Link } from "react-router-dom";

const AdminUserReportBoard = ({
  reports,
  setSelectedReport,
  selectedReport,
  handleReportProcessing,
}) => {
  const modalRef = useRef(null);

  const handleCloseModal = () => {
    setSelectedReport(null);
  };

  const handleClickOutside = (e) => {
    if (modalRef.current && !modalRef.current.contains(e.target)) {
      handleCloseModal();
    }
  };

  useEffect(() => {
    document.addEventListener("mousedown", handleClickOutside);
    return () => {
      document.removeEventListener("mousedown", handleClickOutside);
    };
  }, []);

  return (
    <>
      <div className="report-table-container">
        <table className="admin-user-report-table">
          <thead className="admin-table-title">
            <tr>
              <th className="admin-user-report-item-title">제목</th>
              <th className="admin-user-report-item-date">신고자</th>
              <th className="admin-user-report-item-date">날짜</th>
              <th className="admin-user-report-item-date">진행</th>
            </tr>
          </thead>
          <tbody>
            {reports.length !== 0 ? (
              reports.map((report) => (
                <tr
                  key={report.id}
                  onClick={() => {
                    setSelectedReport(report);
                  }}
                  className="admin-user-report-row"
                >
                  <td
                    className="admin-user-report-item-title"
                    onClick={() => {
                      //console.log(`Report ${report.id} clicked`);
                    }}
                  >
                    {
                      report.review === null ? (
                        report.post.category === "TRAVEL" ? (
                          <div>
                            <Link
                              to={`/recomend_best?id=${report.id}`}
                              key={report.id}
                              state={{ boardid: report.post.id }}
                            >
                              {report.post.title}
                            </Link>
                          </div>
                        ) : (
                          <>{report.post.title}</>
                        )
                      ) : null // 리뷰 관련 추가
                    }
                  </td>
                  <td className="admin-user-report-item-date">
                    {report.reporter.nickname}
                  </td>
                  <td className="admin-user-report-item-date">
                    {report.reportDate.replace("T", " ")}
                  </td>
                  <td className="admin-user-report-item-date">
                    <div
                      className={`admin-user-report-item-status ${
                        report.processingStatus === "PROCEEDING"
                          ? "admin-user-report-item-status-processing"
                          : ""
                      }`}
                    >
                      {report.processingStatus === "PROCEEDING"
                        ? "대기 중"
                        : "완료"}
                    </div>
                  </td>
                </tr>
              ))
            ) : (
              <tr>
                <td colSpan="4" className="admin-user-report-none">
                  신고 내역이 없습니다.
                </td>
              </tr>
            )}
          </tbody>
          {selectedReport && (
            <div className="modal-wrapper" ref={modalRef}>
              <div className="modal-content admin-user-report-modal">
                <div className="modal-header">
                  <h2>신고 정보</h2>
                </div>
                <div className="modal-body">
                  {selectedReport.processingStatus === "PROGRESS_COMPLETE" ? (
                    <>
                      <b>처리완료</b>
                      <p>
                        {selectedReport.reason === "DISGUST" ? (
                          <>선정성, 정치관련, 혐오감</>
                        ) : selectedReport.reason === "ADVERTISEMENT" ? (
                          <>광고성, 도배, 허위정보</>
                        ) : selectedReport.reason ===
                          "INAPPROPRIATE_NICKNAME" ? (
                          <>부적절한 작성자 닉네임</>
                        ) : selectedReport.reason === "COPYRIGHT" ? (
                          <>저작권 위반</>
                        ) : selectedReport.reason === "OTHER" ? (
                          <>
                            기타 사유 :{" "}
                            {selectedReport.reason === "OTHER"
                              ? selectedReport.otherReason
                              : null}
                          </>
                        ) : null}
                      </p>
                      <br />
                      <div className="report-modal-board">
                        <div className="report-tilte">
                          <b>게시글 제목</b>
                        </div>
                        {selectedReport.review === null
                          ? selectedReport.post.title
                          : null}
                        <div className="report-tilte">
                          <br />
                          <b>게시글 내용</b>
                        </div>
                        {selectedReport.review === null
                          ? selectedReport.post.content
                          : null}
                      </div>
                    </>
                  ) : (
                    <>
                      <b>대기 중</b>
                      <p>
                        {selectedReport.reason === "DISGUST" ? (
                          <>선정성, 정치관련, 혐오감</>
                        ) : selectedReport.reason === "ADVERTISEMENT" ? (
                          <>광고성, 도배, 허위정보</>
                        ) : selectedReport.reason ===
                          "INAPPROPRIATE_NICKNAME" ? (
                          <>부적절한 작성자 닉네임</>
                        ) : selectedReport.reason === "COPYRIGHT" ? (
                          <>저작권 위반</>
                        ) : selectedReport.reason === "OTHER" ? (
                          <>
                            기타 사유 :{" "}
                            {selectedReport.reason === "OTHER"
                              ? selectedReport.otherReason
                              : null}
                          </>
                        ) : null}
                      </p>

                      <div className="report-modal-board">
                        <div className="report-tilte">
                          <b>게시글 제목</b>
                        </div>
                        {selectedReport.review === null
                          ? selectedReport.post.title
                          : null}

                        <div className="report-tilte">
                          <br />
                          <b>게시글 내용</b>
                        </div>
                        {selectedReport.review === null
                          ? selectedReport.post.content
                          : null}
                      </div>
                    </>
                  )}
                </div>
                <div className="modal-footer">
                  {selectedReport.processingStatus === "PROGRESS_COMPLETE" ? (
                    <>
                      <button onClick={() => setSelectedReport(null)}>
                        취소
                      </button>
                    </>
                  ) : (
                    <>
                      <button
                        onClick={() => {
                          handleReportProcessing(selectedReport.id);
                        }}
                        style={{ backgroundColor: "red", color: "white" }}
                      >
                        신고 처리
                      </button>
                      <button onClick={() => setSelectedReport(null)}>
                        취소
                      </button>
                    </>
                  )}
                </div>
              </div>
            </div>
          )}
        </table>
      </div>
    </>
  );
};

export default AdminUserReportBoard;
```

</div>
</details>


<details>
  <summary><b>AdminUserReportReview.js ( 리뷰신고 관리 ) </b></summary>
<div markdown="1">

```javascript
import axios from "axios";
import React, { useEffect, useRef, useState } from "react";
import { Link } from "react-router-dom";
import AdminReportReviewDetail from "./AdminReportReviewDetail";

const AdminUserReportReview = ({
  reports,
  setSelectedReport,
  selectedReport,
  handleReportProcessing,
}) => {
  const [reviewImg, setReviewImg] = useState([]);

  const getReviewImg = (reviewId) => {
    axios
      .get("/mapReportImg", {
        params: { id: reviewId },
      })
      .then((res) => {
        const { data } = res;
        setReviewImg(data);
      })
      .catch((e) => {
        console.error(e);
      });
  };

  useEffect(() => {}, [reviewImg]);

  const modalRef = useRef(null);

  const handleCloseModal = () => {
    setSelectedReport(null);
  };

  const handleClickOutside = (e) => {
    if (modalRef.current && !modalRef.current.contains(e.target)) {
      handleCloseModal();
    }
  };

  const reportProcess = (id) => {
    axios
      .post("/reportprocess", {
        id: id,
      })
      .then((res) => {})
      .catch((e) => {
        console.error(e);
      });
  };

  useEffect(() => {
    document.addEventListener("mousedown", handleClickOutside);
    return () => {
      document.removeEventListener("mousedown", handleClickOutside);
    };
  }, []);

  return (
    <>
      <div className="report-table-container">
        <table className="admin-user-report-table">
          <thead className="admin-table-title">
            <tr>
              <th className="admin-user-report-item-title">업체명</th>
              <th className="admin-user-report-item-date">신고자</th>
              <th className="admin-user-report-item-date">날짜</th>
              <th className="admin-user-report-item-date">진행</th>
            </tr>
          </thead>
          <tbody>
            {reports.length !== 0 ? (
              reports.map((report) => (
                <tr
                  key={report.id}
                  onClick={() => {
                    setSelectedReport(report);
                  }}
                  className="admin-user-report-row"
                >
                  <td
                    className="admin-user-report-item-title"
                    onClick={() => {
                      // console.log("콘솔값", report.review.id);
                      getReviewImg(report.review.id);
                    }}
                  >
                    {
                      report.review === null ? null : (
                        <>{report.review.location.facility_name}</>
                      ) // 리뷰 관련 추가
                    }
                  </td>
                  <td className="admin-user-report-item-date">
                    {report.reporter.nickname}
                  </td>
                  <td className="admin-user-report-item-date">
                    {report.reportDate.replace("T", " ")}
                  </td>
                  <td className="admin-user-report-item-date">
                    <div
                      className={`admin-user-report-item-status ${
                        report.processingStatus === "PROCEEDING"
                          ? "admin-user-report-item-status-processing"
                          : ""
                      }`}
                    >
                      {report.processingStatus === "PROCEEDING"
                        ? "대기 중"
                        : "완료"}
                    </div>
                  </td>
                </tr>
              ))
            ) : (
              <tr>
                <td colSpan="4" className="admin-user-report-none">
                  신고 내역이 없습니다.
                </td>
              </tr>
            )}
          </tbody>
          {selectedReport && (
            <div className="modal-wrapper" ref={modalRef}>
              <div className="modal-content admin-user-report-modal">
                <div className="modal-header">
                  <h2>신고 정보</h2>
                </div>
                <div className="modal-body">
                  {selectedReport.processingStatus === "PROGRESS_COMPLETE" ? (
                    <>
                      <b>처리완료</b>
                      <p>
                        {selectedReport.reason === "DISGUST" ? (
                          <>선정성, 정치관련, 혐오감</>
                        ) : selectedReport.reason === "ADVERTISEMENT" ? (
                          <>광고성, 도배, 허위정보</>
                        ) : selectedReport.reason ===
                          "INAPPROPRIATE_NICKNAME" ? (
                          <>부적절한 작성자 닉네임</>
                        ) : selectedReport.reason === "COPYRIGHT" ? (
                          <>저작권 위반</>
                        ) : selectedReport.reason === "OTHER" ? (
                          <>
                            기타 사유 :{" "}
                            {selectedReport.reason === "OTHER"
                              ? selectedReport.otherReason
                              : null}
                          </>
                        ) : null}
                      </p>
                      <div className="report-modal-board">
                        <div className="report-tilte">
                          <b>리뷰 내용</b>
                        </div>
                        <div className="report-review-content">
                          <AdminReportReviewDetail
                            setMyPageReviewAction={0}
                            reviewdata={selectedReport.review}
                            handleDelete={0}
                          />
                        </div>
                      </div>
                    </>
                  ) : (
                    <>
                      <b>대기 중</b>
                      <p>
                        {selectedReport.reason === "DISGUST" ? (
                          <>선정성, 정치관련, 혐오감</>
                        ) : selectedReport.reason === "ADVERTISEMENT" ? (
                          <>광고성, 도배, 허위정보</>
                        ) : selectedReport.reason ===
                          "INAPPROPRIATE_NICKNAME" ? (
                          <>부적절한 작성자 닉네임</>
                        ) : selectedReport.reason === "COPYRIGHT" ? (
                          <>저작권 위반</>
                        ) : selectedReport.reason === "OTHER" ? (
                          <>
                            기타 사유 :{" "}
                            {selectedReport.reason === "OTHER"
                              ? selectedReport.otherReason
                              : null}
                          </>
                        ) : null}
                      </p>

                      <div className="report-modal-board">
                        <div className="report-tilte">
                          <b>리뷰 내용</b>
                        </div>
                        <div className="report-review-content">
                          <AdminReportReviewDetail
                            setMyPageReviewAction={0}
                            reviewdata={selectedReport.review}
                            handleDelete={0}
                          />
                        </div>
                      </div>
                    </>
                  )}
                </div>
                <div className="modal-footer">
                  {selectedReport.processingStatus === "PROGRESS_COMPLETE" ? (
                    <>
                      <button onClick={() => setSelectedReport(null)}>
                        취소
                      </button>
                    </>
                  ) : (
                    <>
                      <button
                        onClick={() => {
                          handleReportProcessing(selectedReport.id);
                          reportProcess(selectedReport.review.id);
                        }}
                        style={{ backgroundColor: "red", color: "white" }}
                      >
                        신고 처리
                      </button>
                      <button onClick={() => setSelectedReport(null)}>
                        취소
                      </button>
                    </>
                  )}
                </div>
              </div>
            </div>
          )}
        </table>
      </div>
    </>
  );
};

export default AdminUserReportReview;
```

</div>
</details>


<details>
  <summary><b>AdminInquiry.js ( 문의답변 ) </b></summary>
<div markdown="1">

```javascript
import React, { useEffect, useState } from "react";
import AdminInquiryList from "./AdminInquiryList";
import AdminInquiryDetail from "./AdminInquiryDetail";
import "../../Styles/MyInquiryAdmin.css";
import HeaderAdmin from "../HeaderAdmin.js";
import Footer from "../Footer.js";
import BgLeft from "../BgLeft.js";
import axios from "axios";

const AdminInquiry = () => {
  const [inquiryAdminAction, setInquiryAdminAction] = useState(0);
  const [inquiryAdminList, setInquiryAdminList] = useState([]);
  const [inquiryAdminData, setInquiryAdminData] = useState({});

  const getInquiryListAll = () => {
    axios
      .get("/inquiryadminlist")
      .then((res) => {
        const { data } = res;
        setInquiryAdminList(data);
      })
      .catch((e) => {
        console.log(e);
      });
  };

  useEffect(() => {
    getInquiryListAll();
  }, []);

  return (
    <>
      {/* <BgLeft />
      <main className="admin-main">
        <HeaderAdmin />
        <section className="admin-page"> */}
      <div className="admin-Inquiry-container">
        {inquiryAdminAction === 0 && ( // 문의 리스트
          <AdminInquiryList
            inquiryAdminList={inquiryAdminList}
            setInquiryAdminData={setInquiryAdminData}
            setInquiryAdminAction={setInquiryAdminAction}
            getInquiryListAll={getInquiryListAll}
          />
        )}
        {inquiryAdminAction === 1 && ( // 문의 상세내용
          <AdminInquiryDetail
            inquiryAdminList={inquiryAdminList}
            inquiryAdminData={inquiryAdminData}
            setInquiryAdminData={setInquiryAdminData}
            setInquiryAdminAction={setInquiryAdminAction}
            getInquiryListAll={getInquiryListAll}
          />
        )}
      </div>
      {/* </section>
        <Footer />
      </main> */}
    </>
  );
};

export default AdminInquiry;
```

</div>
</details>


<details>
  <summary><b>AdminInquiryList.js ( 문의답변 리스트 ) </b></summary>
<div markdown="1">

```javascript
import React, { useEffect, useState } from "react";

const AdminInquiryList = ({
  inquiryAdminList,
  setInquiryAdminData,
  setInquiryAdminAction,
  getInquiryListAll,
}) => {
  // 문의 카테고리 선택
  const [selectedInquiry, setSelectedInquiry] = useState("All");
  useEffect(() => {
    const inquiryAll = document.getElementById("inquiryAll");
    const inquiryWating = document.getElementById("inquiryWating");
    const inquiryWComplete = document.getElementById("inquiryWComplete");

    if (selectedInquiry === "All") {
      inquiryAll.className = "inquiryadminbox1 inquiry_selected";
      inquiryWating.className = "inquiryadminbox1";
      inquiryWComplete.className = "inquiryadminbox1";
    } else if (selectedInquiry === "Wating") {
      inquiryAll.className = "inquiryadminbox1";
      inquiryWating.className = "inquiryadminbox1 inquiry_selected";
      inquiryWComplete.className = "inquiryadminbox1";
    } else if (selectedInquiry === "Complete") {
      inquiryAll.className = "inquiryadminbox1";
      inquiryWating.className = "inquiryadminbox1";
      inquiryWComplete.className = "inquiryadminbox1 inquiry_selected";
    }
  }, [selectedInquiry]);

  const [inquiryadminstate, setInquiryadminstate] = useState(0);
  // inquiryadminstate = 0 => 전체 문의 , inquiryadminstate = 1 => 답변 대기 , inquiryadminstate = 2 = > 답변 완료

  useEffect(() => {
    getInquiryListAll();
  }, [inquiryadminstate]);
  return (
    <>
      <div className="inquiryAdminHeader">
        <h4>1:1문의 관리</h4>
      </div>
      <div className="inquiryadminbox">
        <div
          className="inquiryadminbox1"
          id="inquiryAll"
          onClick={() => {
            setSelectedInquiry("All");
            setInquiryadminstate(0);
          }}
        >
          <b>전체 문의</b>
          <br />
          <b>{inquiryAdminList.length}</b>
        </div>
        <div
          className="inquiryadminbox1"
          id="inquiryWating"
          onClick={() => {
            setSelectedInquiry("Wating");
            setInquiryadminstate(1);
          }}
        >
          <b>답변 대기</b>
          <br />
          <b>
            {
              inquiryAdminList.filter(
                (data) => data.answer_status === "PENDING"
              ).length
            }
          </b>
        </div>
        <div
          className="inquiryadminbox1"
          id="inquiryWComplete"
          onClick={() => {
            setSelectedInquiry("Complete");
            setInquiryadminstate(2);
          }}
        >
          <b>답변 완료</b>
          <br />
          <b>
            {
              inquiryAdminList.filter(
                (data) => data.answer_status === "ANSWERED"
              ).length
            }
          </b>
        </div>
      </div>
      <hr className="inquiryhr1" />
      {inquiryAdminList.length !== 0 && inquiryadminstate === 0 ? (
        inquiryAdminList.map((a, i) => (
          <div
            className="inquiryMain"
            onClick={() => {
              setInquiryAdminData(a);
              setInquiryAdminAction(1);
            }}
          >
            <div className="inquiryAdminList">
              <div className="inquiryAdminTitleEllipsis">
                <b className="inquiryMainTitle">{a.title}</b>
              </div>
              {a.answer_status === "PENDING" ? (
                <div className="inquiryadminStatusWait">답변 대기</div>
              ) : (
                <div className="inquiryadminStatusComplete">답변 완료</div>
              )}
              <b className="inquiryMainDate">
                {/* {new Date(a.uploadDate).toISOString().split("T")[0]} */}
                {a.uploadDate.substring(0, 10).replace("T", " ")}
              </b>
            </div>
            <hr className="inquiryhr2" />
          </div>
        ))
      ) : inquiryAdminList.length !== 0 && inquiryadminstate === 1 ? (
        inquiryAdminList
          .filter((data) => data.answer_status === "PENDING")
          .map((a, i) => (
            <div
              className="inquiryMain"
              onClick={() => {
                setInquiryAdminData(a);
                setInquiryAdminAction(1);
              }}
            >
              <div className="inquiryAdminList">
                <div className="inquiryAdminTitleEllipsis">
                  <b className="inquiryMainTitle">{a.title}</b>
                </div>
                {a.answer_status === "PENDING" ? (
                  <div className="inquiryadminStatusWait">답변 대기</div>
                ) : (
                  <div className="inquiryadminStatusComplete">답변 완료</div>
                )}
                <b className="inquiryMainDate">
                  {/* {new Date(a.uploadDate).toISOString().split("T")[0]} */}
                  {a.uploadDate.substring(0, 10).replace("T", " ")}
                </b>
              </div>
              <hr className="inquiryhr2" />
            </div>
          ))
      ) : inquiryAdminList.length !== 0 && inquiryadminstate === 2 ? (
        inquiryAdminList
          .filter((data) => data.answer_status === "ANSWERED")
          .map((a, i) => (
            <div
              className="inquiryMain"
              onClick={() => {
                setInquiryAdminData(a);
                setInquiryAdminAction(1);
              }}
            >
              <div className="inquiryAdminList">
                <div className="inquiryAdminTitleEllipsis">
                  <b className="inquiryMainTitle">{a.title}</b>
                </div>
                {a.answer_status === "PENDING" ? (
                  <div className="inquiryadminStatusWait">답변 대기</div>
                ) : (
                  <div className="inquiryadminStatusComplete">답변 완료</div>
                )}
                <b className="inquiryMainDate">
                  {/* {new Date(a.uploadDate).toISOString().split("T")[0]} */}
                  {a.uploadDate.substring(0, 10).replace("T", " ")}
                </b>
              </div>
              <hr className="inquiryhr2" />
            </div>
          ))
      ) : (
        <div className="inquiryNone">문의내역이 없습니다.</div>
      )}
    </>
  );
};

export default AdminInquiryList;
```

</div>
</details>


<details>
  <summary><b>AdminInquiryDetail.js ( 문의답변 상세 ) </b></summary>
<div markdown="1">

```javascript
import React, { useState } from "react";
import AdminInquiryWrite from "./AdminInquiryWrite";
import AdminInquiryUpdate from "./AdminInquiryUpdate";
import { FaAngleLeft } from "react-icons/fa";
import axios from "axios";

const AdminInquiryDetail = ({
  inquiryAdminList,
  inquiryAdminData,
  setInquiryAdminData,
  setInquiryAdminAction,
  getInquiryListAll,
}) => {
  const [inquiryadmincheck, setInquiryadmincheck] = useState(0);

  const inquiryAnswerDelete = () => {
    axios
      .post("/inquiryAnswerDelete", {
        id: inquiryAdminData.id,
        answer_status: "PENDING",
      })
      .then((res) => {
        getInquiryListAll();
        setInquiryAdminData(res.data);
        setInquiryAdminAction(1);
      })
      .catch((e) => {
        console.error(e);
      });
  };

  return (
    <>
      <div className="inquiryAdminHeader">
        <div className="inquiryAdminBack-Box">
          <div
            className="inquiryAdminBack-left"
            onClick={() => {
              setInquiryAdminAction(0);
            }}
          >
            <FaAngleLeft className="inquiryBack-icon" />
          </div>
        </div>
        <h4>1:1문의 관리</h4>
      </div>
      <hr className="inquiryAdminhr" />
      <div className="inquiryDetail1">
        <div className="inquiryDetail2">
          <div className="inquiryMainTitleBox">
            <b className="inquiryMainTitle">{inquiryAdminData.title}</b>
          </div>
          <b className="inquiryMainDate">
            {/* {new Date(inquiryAdminData.uploadDate).toISOString().split("T")[0]} */}
            {inquiryAdminData.uploadDate.substring(0, 10).replace("T", " ")}
          </b>
          <div className="inquiryadminusername">
            <b>작성자 : {inquiryAdminData.user.email}</b>
          </div>
          <div className="inquiryAdminDetailContent">
            {inquiryAdminData.content}
          </div>
        </div>
      </div>
      <br />
      <hr className="inquiryhr1" />
      {/* 답변내용 */}
      {inquiryAdminData.answer_status === "ANSWERED" &&
      inquiryadmincheck === 0 ? (
        <>
          <div className="inquiryDetail1">
            <div className="detailSpace">
              <b className="inquiryAdminAnswerTitle">답변</b>
              <br />
              <b className="inquiryMainDate">
                {/* {new Date(inquiryAdminData.reportDate).toISOString().split("T")[0]} */}
                {inquiryAdminData.uploadDate.substring(0, 10).replace("T", " ")}
              </b>
            </div>
            <div className="inquiryAdminDetailContent1">
              {inquiryAdminData.answerContent}
            </div>
          </div>
          <div className="inquiryWriteBox">
            <button
              className="inquiryBtn"
              onClick={() => {
                setInquiryadmincheck(1);
              }}
            >
              수정
            </button>
            <button
              className="inquiryBtn2"
              onClick={() => {
                inquiryAnswerDelete();
              }}
            >
              답변삭제
            </button>
          </div>
        </>
      ) : null}
      <br />
      {inquiryAdminData.answer_status === "PENDING" &&
      inquiryadmincheck === 0 ? (
        <div className="inquiryWriteBox">
          <AdminInquiryWrite
            inquiryAdminData={inquiryAdminData}
            setInquiryAdminAction={setInquiryAdminAction}
            getInquiryListAll={getInquiryListAll}
            setInquiryAdminData={setInquiryAdminData}
          />
        </div>
      ) : null}

      {inquiryadmincheck === 1 ? (
        <div className="inquiryWriteBox">
          <AdminInquiryUpdate
            inquiryAdminData={inquiryAdminData}
            setInquiryAdminAction={setInquiryAdminAction}
            getInquiryListAll={getInquiryListAll}
            setInquiryAdminData={setInquiryAdminData}
            setInquiryadmincheck={setInquiryadmincheck}
          />
        </div>
      ) : null}
    </>
  );
};

export default AdminInquiryDetail;
```

</div>
</details>


<details>
  <summary><b>AdminInquiryWrite.js ( 문의답변 작성 ) </b></summary>
<div markdown="1">

```javascript
import React, { useRef, useState } from "react";
import "bootstrap/dist/css/bootstrap.css";
import Form from "react-bootstrap/Form";
import axios from "axios";

const AdminInquiryWrite = ({
  inquiryAdminData,
  setInquiryAdminAction,
  getInquiryListAll,
  setInquiryAdminData,
}) => {
  const contentRef = useRef();

  const [inquiryAdminAlert, setInquiryAdminAlert] = useState(0);

  const inquiryAdminWrite = () => {
    if (
      contentRef.current.value === "" ||
      contentRef.current.value === undefined
    ) {
      contentRef.current.focus();
      setInquiryAdminAlert(1);
      return false;
    }
    axios
      .post("/inquiryanswer", {
        id: inquiryAdminData.id,
        answer_status: "ANSWERED",
        answerContent: contentRef.current.value,
      })
      .then((res) => {
        getInquiryListAll();
        setInquiryAdminData(res.data);
        setInquiryAdminAction(1);
      })
      .catch((e) => {
        console.log(e);
      });
  };

  const inquiryAdminContentChange = () => {
    if (
      contentRef.current.value !== "" ||
      contentRef.current.value !== undefined
    ) {
      setInquiryAdminAlert(0);
    }
  };

  const [inquiryWriteLength, setInquiryWriteLength] = useState(0); // 문의 답변 길이

  return (
    <>
      <div className="writeForm">
        <Form>
          <Form.Group className="mb-3 writeFormContent">
            <Form.Label></Form.Label>
            <Form.Control
              as="textarea"
              rows={3}
              placeholder="답변 내용을 입력하세요"
              className="contentForm"
              style={{ resize: "none" }}
              ref={contentRef}
              maxLength={1000}
              onChange={() => {
                inquiryAdminContentChange();
                setInquiryWriteLength(contentRef.current.value.length);
              }}
            />
          </Form.Group>
          {inquiryAdminAlert === 1 ? (
            <div className="inquiryWriteAlert">
              <p>내용을 입력하세요.</p>
            </div>
          ) : inquiryWriteLength < 1000 ? (
            <div className="inquiryWriteTitleLength">
              <div className="inquiryWriteTitleBox">
                <p>{inquiryWriteLength} / 1000</p>
              </div>
            </div>
          ) : (
            <div className="inquiryWriteTitleLength">
              <div className="inquiryWriteTitleBox">
                <p>
                  <span className="inquiryWriteRed">{inquiryWriteLength}</span>/
                  30
                </p>
              </div>
            </div>
          )}
        </Form>
        <div className="inquiryWriteBox">
          <button
            className="inquiryBtn"
            onClick={() => {
              inquiryAdminWrite();
              // setInquiryAdminAction(0);
            }}
          >
            저장
          </button>
        </div>
      </div>
    </>
  );
};

export default AdminInquiryWrite;

```

</div>
</details>



<details>
  <summary><b>AdminInquiryUpdate.js ( 문의답변 수정 ) </b></summary>
<div markdown="1">

```javascript
import React, { useState, useRef } from "react";
import "bootstrap/dist/css/bootstrap.css";
import Form from "react-bootstrap/Form";
import axios from "axios";

const AdminInquiryUpdate = ({
  inquiryAdminData,
  setInquiryAdminAction,
  getInquiryListAll,
  setInquiryAdminData,
  setInquiryadmincheck,
}) => {
  const contentRef = useRef();

  const [inquiryAdminAlert, setInquiryAdminAlert] = useState(0);

  const inquiryAdminUpdate = () => {
    if (
      contentRef.current.value === "" ||
      contentRef.current.value === undefined
    ) {
      contentRef.current.focus();
      setInquiryAdminAlert(1);
      return false;
    }
    axios
      .post("/inquiryUpdateAnswer", {
        id: inquiryAdminData.id,
        answerContent: contentRef.current.value,
      })
      .then((res) => {
        getInquiryListAll();
        setInquiryAdminData(res.data);
        setInquiryadmincheck(0);
        setInquiryAdminAction(1);
      })
      .catch((e) => {
        console.log(e);
      });
  };

  const inquiryAdminContentChange = () => {
    if (
      contentRef.current.value !== "" ||
      contentRef.current.value !== undefined
    ) {
      setInquiryAdminAlert(0);
    }
  };

  const [inquiryWriteLength, setInquiryWriteLength] = useState(
    inquiryAdminData.answerContent.length
  ); // 문의 내용 길이 , 초기값 defaultValue

  return (
    <>
      <div className="writeForm">
        <Form>
          <Form.Group className="mb-3 writeFormContent">
            <Form.Label></Form.Label>
            <Form.Control
              as="textarea"
              rows={3}
              placeholder="문의 내용을 입력하세요"
              className="contentForm"
              defaultValue={inquiryAdminData.answerContent}
              style={{ resize: "none" }}
              ref={contentRef}
              maxLength={1000}
              onChange={() => {
                inquiryAdminContentChange();
                setInquiryWriteLength(contentRef.current.value.length);
              }}
            />
          </Form.Group>
          {inquiryAdminAlert === 1 ? (
            <div className="inquiryWriteAlert">
              <p>내용을 입력하세요.</p>
            </div>
          ) : inquiryWriteLength < 1000 ? (
            <div className="inquiryWriteTitleLength">
              <div className="inquiryWriteTitleBox">
                <p>{inquiryWriteLength} / 1000</p>
              </div>
            </div>
          ) : (
            <div className="inquiryWriteTitleLength">
              <div className="inquiryWriteTitleBox">
                <p>
                  <span className="inquiryWriteRed">{inquiryWriteLength}</span>/
                  1000
                </p>
              </div>
            </div>
          )}
        </Form>
        <div className="inquiryWriteBox">
          <button
            className="inquiryBtn"
            onClick={() => {
              inquiryAdminUpdate();
            }}
          >
            수정
          </button>
        </div>
      </div>
    </>
  );
};

export default AdminInquiryUpdate;

```

</div>
</details>