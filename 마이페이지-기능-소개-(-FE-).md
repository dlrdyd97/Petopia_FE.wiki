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
  <summary><b>UserMypage.js ( 마이페이지 메인 ) </b></summary>
<div markdown="1">     
  
```javascript
import React, { useState, useEffect } from "react";

import Header from "../Components/Header.js";
import Footer from "../Components/Footer.js";
import BgLeft from "../Components/BgLeft.js";

import { NavLink, useNavigate } from "react-router-dom";

import "../Styles/UserMypage.css";
import {
  FaUser,
  FaHeart,
  FaComment,
  FaEdit,
  FaCheck,
  FaTimes,
  FaAngleRight,
  FaQuestionCircle,
} from "react-icons/fa";

import MyInquiry from "../Components/MyPage/MyInquiry.js";
import axios from "axios";
import UserUpdateComponent from "../Components/UserUpdateComponent.js";
import LikeList from "../Components/UserBoardsLike/LikeList.js";
import MyReviewList from "../Components/MyPage/MyReviewList.js";

const UserMypage = () => {
  const [nickname, setNickname] = useState("사용자 닉네임");
  const [editingNickname, setEditingNickname] = useState(false);
  const [tempNickname, setTempNickname] = useState("");
  const [imageSrc, setImageSrc] = useState(null); // 이미지 미리보기 URL
  const defaultProfileImage = "/img/Default_profile.png"; // 기본 이미지 파일명
  const [postCount, setPostCount] = useState(0);
  const [userReviewCount, setUserReviewCount] = useState(0);
  const [userInquiryCount, setUserInquiryCount] = useState(0);
  const handleNicknameChange = (event) => {
    setTempNickname(event.target.value);
  };

  const handleEditClick = () => {
    setTempNickname(nickname);
    setEditingNickname(true);
  };

  const handleConfirmClick = () => {
    setNickname(tempNickname);
    changeNickname();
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

  // useEffect(() => {
  //   // 네이버 로그인 SDK 초기화
  //   window.naver && window.naver.login && window.naver.login.init();
  // }, []);

  // 카카오 rest api key
  const Rest_api_key = `${process.env.REACT_APP_RESTAPI_KAKAO_APP_KEY}`;

  const handleLogoutClick = () => {
    if (sessionStorage.getItem("socialSession") === "naver") {
      // 네이버 로그아웃
      localStorage.removeItem("com.naver.nid.access_token");
      localStorage.removeItem("access_token");
    } else if (sessionStorage.getItem("socialSession") === "kakao") {
      // 카카오 로그아웃
      // window.Kakao.init(Rest_api_key);
      // window.Kakao.isInitialized();
      // window.Kakao.Auth.logout(function (response) {
      //   if (response === true) {
      //     window.Kakao.Auth.setAccessToken(undefined); // 토큰 제거
      //     sessionStorage.clear(); // 세션 제거
      //     localStorage.clear(); // 로컬스토리지 제거
      //   }
      // });
      localStorage.removeItem("access_token");
    } else if (
      sessionStorage.getItem("email") === undefined ||
      sessionStorage.getItem("email") === "" ||
      sessionStorage.getItem("email") === null
    ) {
      alert("로그인이 필요합니다.");
    } else {
      alert("로그아웃 되었습니다.");
    }
    sessionStorage.removeItem("email");
    sessionStorage.removeItem("socialSession");
    window.location.href = `http://localhost:3000/`;
  };
  const navigate = useNavigate();

  const [userInfo, setUserInfo] = useState({});
  const signUpCheck = () => {
    if (
      sessionStorage.getItem("email") !== undefined &&
      sessionStorage.getItem("email") !== "" &&
      sessionStorage.getItem("email") !== null
    ) {
      axios
        .post("/user/getuserinfo", {
          email: sessionStorage.getItem("email"),
        })
        .then((res) => {
          if (res.data === null || res.data === undefined || res.data === "") {
            alert("로그인이 필요합니다.");

            navigate("/");
          } else {
            setUserInfo({
              profile: res.data.profileImage,
              nickname: res.data.nickname,
            });
            setNickname(res.data.nickname);
          }
        })
        .catch((e) => {
          console.error(e);
        });
    }
  };

  const changeNickname = () => {
    axios
      .post("/user/updatenickname", {
        email: sessionStorage.getItem("email"),
        nickname: tempNickname,
      })
      .then((res) => {})
      .catch((e) => {
        console.error(e);
      });
  };

  const changeProFileImg = (e) => {
    const formData = new FormData();
    formData.append("uploadfiles", e.target.files[0]);

    axios
      .post("/user/updateprofileimg", formData, {
        params: {
          email: sessionStorage.getItem("email"),
        },
      })
      .then((res) => {
        signUpCheck();
      })
      .catch((e) => {
        console.error(e);
      });
  };

  const clickUserUpdate = () => {
    if (
      sessionStorage.getItem("email") === null ||
      sessionStorage.getItem("email") === "" ||
      sessionStorage.getItem("email") === undefined
    ) {
      alert("로그인이 필요합니다.");
    } else {
      // navigate("/userupdate");
      setMyPageAction(1);
    }
  };

  const myPostCount = () => {
    axios
      .get("/myPostCount", {
        params: { email: sessionStorage.getItem("email") },
      })
      .then((response) => {
        setPostCount(response.data);
      })
      .catch((error) => {
        console.error(error);
      });
  };

  const reviewCount = () => {
    axios
      .get("/mapReviewCount", {
        params: { email: sessionStorage.getItem("email") },
      })
      .then((response) => {
        setUserReviewCount(response.data);
      })
      .catch((error) => {
        console.error(error);
      });
  };

  const inquiryCount = () => {
    axios
      .get("/inquiryCount", {
        params: { email: sessionStorage.getItem("email") },
      })
      .then((response) => {
        setUserInquiryCount(response.data);
      })
      .catch((error) => {
        console.error(error);
      });
  };

  const [myPageAction, setMyPageAction] = useState(0); // 마이페이지 액션
  // [액션 1 : 회원정보 수정] , [액션 2 : 관심목록] , [액션 3 : 리뷰 관리] , [액션 4 : 1:1 문의]

  useEffect(() => {
    signUpCheck();
    setMyPageAction(0);
    myPostCount();
    reviewCount();
    inquiryCount();
  }, [nickname]);

  return (
    <>
      <BgLeft />

      <main>
        <Header />
        <section className="user-mypage">
          <div className="user-mypage-area">
            <div className="user-profile">
              <div className="profile-image">
                <label htmlFor="profile-image-upload">
                  <img
                    src={
                      userInfo.profile !== null &&
                      userInfo.profile !== "" &&
                      userInfo.profile !== undefined
                        ? userInfo.profile.includes("ssl.pstatic.net")
                          ? userInfo.profile
                          : userInfo.profile.includes("http://k.kakaocdn")
                          ? userInfo.profile
                          : process.env.PUBLIC_URL +
                            "/uploadimgs/" +
                            userInfo.profile
                        : null
                    }
                    alt="프로필 이미지"
                    className="profile-image-preview"
                  />
                </label>
                <input
                  type="file"
                  id="profile-image-upload"
                  accept="image/*"
                  onChange={changeProFileImg}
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
                  <div className="user-nickname">
                    {userInfo.nickname !== null &&
                    userInfo.nickname !== undefined &&
                    userInfo.nickname !== ""
                      ? userInfo.nickname
                      : "사용자 닉네임"}
                  </div>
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
                내 글 <span className="category-count">{postCount}</span>
              </div>
              <div className="category-item">
                내 리뷰
                <span className="category-count">{userReviewCount}</span>
              </div>
              <div className="category-item">
                내 문의
                <span className="category-count">{userInquiryCount}</span>
              </div>
            </div>
          </div>
          <div className="separationArea" />
          {myPageAction === 0 ? (
            <div className="user-sections">
              <div
                className="user-section"
                onClick={() => {
                  clickUserUpdate(); // [액션 1 : 회원정보 수정]
                }}
                style={{ cursor: "pointer" }}
              >
                <div className="user-section-icon">
                  <FaUser className="user-info-icon" />
                </div>
                <div className="user-section-title">회원정보 수정</div>
                <div className="user-section-icon2">
                  <FaAngleRight className="user-info-icon2" />
                </div>
              </div>
              {/* <NavLink to="/userWatchlist" className="active-link"> */}
              <div
                className="user-section"
                onClick={() => {
                  if (sessionStorage.getItem("email") != null) {
                    setMyPageAction(2); // [액션 2 : 관심목록]
                  } else {
                    navigate("/login");
                  }
                }}
              >
                <div className="user-section-icon">
                  <FaHeart className="user-info-icon" />
                </div>
                <div className="user-section-title">관심목록</div>
                <div className="user-section-icon2">
                  <FaAngleRight className="user-info-icon2" />
                </div>
              </div>
              {/* </NavLink> */}
              {/* <NavLink to="/myreview" className="active-link"> */}
              <div
                className="user-section"
                onClick={() => {
                  if (sessionStorage.getItem("email") != null) {
                    setMyPageAction(3); // [액션 3 : 리뷰 관리]
                  } else {
                    navigate("/login");
                  }
                }}
              >
                <div className="user-section-icon">
                  <FaComment className="user-info-icon" />
                </div>
                <div className="user-section-title">리뷰 관리</div>
                <div className="user-section-icon2">
                  <FaAngleRight className="user-info-icon2" />
                </div>
              </div>
              {/* </NavLink> */}
              {/* <NavLink to="/usermypageinquiry" className="active-link"> */}
              <div
                className="user-section"
                onClick={() => {
                  if (sessionStorage.getItem("email") != null) {
                    setMyPageAction(4); // [액션 4 : 1:1 문의]
                  } else {
                    navigate("/login");
                  }
                }}
              >
                <div className="user-section-icon">
                  <FaQuestionCircle className="user-info-icon" />
                </div>
                <div className="user-section-title">1:1 문의</div>
                <div className="user-section-icon2">
                  <FaAngleRight className="user-info-icon2" />
                </div>
              </div>
              {/* </NavLink> */}
              <div className="separationArea" />
            </div>
          ) : myPageAction === 1 ? ( // [액션 1 : 회원정보 수정]
            <>
              <UserUpdateComponent setMyPageAction={setMyPageAction} />
            </>
          ) : myPageAction === 2 ? ( // [액션 2 : 관심목록]
            <>
              <LikeList setMyPageAction={setMyPageAction} />
            </>
          ) : myPageAction === 3 ? ( // [액션 3 : 리뷰 관리]
            <MyReviewList
              setMyPageAction={setMyPageAction}
              reviewCount={reviewCount}
            />
          ) : myPageAction === 4 ? ( // [액션 4 : 1:1 문의]
            <>
              <MyInquiry
                setMyPageAction={setMyPageAction}
                inquiryCount={inquiryCount}
              />
            </>
          ) : null}

          <div className="user-mypage-area">
            {myPageAction === 0 ? (
              <div class="button-wrapper">
                <div class="logout-button-wrapper">
                  <button class="logout-button" onClick={handleLogoutClick}>
                    로그아웃
                  </button>
                </div>
                {sessionStorage.getItem("email") === "admin@admin.com" ? (
                  <div class="admin-button-wrapper">
                    <NavLink to="/adminmypage">
                      <button class="admin-button">관리자 페이지</button>
                    </NavLink>
                  </div>
                ) : null}
              </div>
            ) : null}
          </div>
        </section>
        <Footer />
      </main>
    </>
  );
};

export default UserMypage;

```

</div>
</details>


<details>
  <summary><b>UserUpdateComponent.js ( 회원정보 수정 ) </b></summary>
<div markdown="1">     
  
```javascript
import "../Styles/Login.css";
import { useRef, useState, useEffect } from "react";
import { useNavigate } from "react-router-dom";
import axios from "axios";
import { FaAngleLeft } from "react-icons/fa";

const UserUpdateComponent = ({ setMyPageAction }) => {
  const name = useRef("");
  const nickname = useRef("");
  const password1 = useRef("");
  const password2 = useRef("");

  const [currentName, setCurrentName] = useState("");
  const [currentNickname, setCurrentNickname] = useState("");

  const handleNameChange = (event) => {
    setCurrentName(event.target.value);
  };

  const handleNickNameChange = (event) => {
    setCurrentNickname(event.target.value);
  };

  const regCheck = /[\{\}\[\]\/?.,;:|\)*~`!^\-_+<>@\#$%&\\\=\(\'\"]/gi;

  const navigate = useNavigate();

  const clickUserUpdate = (event) => {
    if (
      regCheck.test(name.current.value) ||
      regCheck.test(nickname.current.value)
    ) {
      alert("특수문자는 포함될 수 없습니다.");
    } else if (password1.current.value !== password2.current.value) {
      alert("비밀번호가 일치하지 않습니다.");
    } else {
      updateUserInfo();
    }
  };

  useEffect(() => {
    selectUserInfo();
  }, []);

  const selectUserInfo = () => {
    axios
      .post("/user/getuserinfo", {
        email: sessionStorage.getItem("email"),
      })
      .then((res) => {
        if (res.data === null || res.data === undefined || res.data === "") {
          alert("가입되지 않은 회원입니다.");
        } else if (res.data.provider !== "petopia") {
          alert("펫토피아 계정이 아닙니다.");
          setCurrentName(res.data.name);
          setCurrentNickname(res.data.nickname);
        } else {
          setCurrentName(res.data.name);
          setCurrentNickname(res.data.nickname);
        }
      })
      .catch((e) => {
        console.error(e);
      });
  };

  const updateUserInfo = () => {
    axios
      .post("/user/updateuserinfo", {
        email: sessionStorage.getItem("email"),
        name: currentName,
        nickname: currentNickname,
        password: password1.current.value,
      })
      .then((res) => {
        alert("회원 정보를 수정하였습니다. \n다시 로그인 해주세요.");
        removeSessionStorage().then(() => {
          window.location.href = `http://localhost:3000/login`;
        });
      })
      .catch((e) => {
        console.error(e);
      });
  };

  const removeSessionStorage = async () => {
    sessionStorage.removeItem("email");
    sessionStorage.removeItem("socialSession");
    localStorage.removeItem("com.naver.nid.access_token");
    localStorage.removeItem("access_token");
  };

  const clickUserDelete = () => {
    const deleteConfirm = window.confirm("회원 탈퇴 하시겠습니까?");
    if (deleteConfirm) {
      axios
        .post("/user/withdrawal", {
          email: sessionStorage.getItem("email"),
        })
        .then((res) => {
          localStorage.removeItem("com.naver.nid.access_token");
          localStorage.removeItem("access_token");
          sessionStorage.removeItem("email");
          sessionStorage.removeItem("socialSession");
          alert("계정을 탈퇴처리 하였습니다.");
          window.location.href = `http://localhost:3000/`;
        });
    }
  };

  return (
    <>
      <div className="inquiryHeader">
        <div
          className="inquiryBack-left"
          onClick={() => {
            setMyPageAction(0);
          }}
        >
          <FaAngleLeft className="inquiryBack-icon" />
        </div>
        <h4>회원정보 수정</h4>
      </div>
      <div className="container loginComponent">
        <div className="input-form-backgroud row">
          <div className="input-form col-md-12 mx-auto signUpForm">
            <h4 className="mb-3 signUpText">회원 정보 수정</h4>
            <form
              className="validation-form is-invalid"
              id="submitForm"
              onSubmit={(event) => event.preventDefault()}
            >
              <div className="signUpRow">
                <div className="col-md-5 mb-3 signUpName">
                  {/* <Form.Text muted className="formText">
                    성명
                  </Form.Text> */}
                  <label htmlFor="name"></label>
                  <input
                    type="text"
                    className="form-control signUpFormInput"
                    id="name"
                    name="name"
                    ref={name}
                    placeholder="이름"
                    maxLength="10"
                    required
                    value={currentName}
                    onChange={handleNameChange}
                  />

                  <div className="invalid-feedback">이름을 입력해주세요.</div>
                </div>
                <div className="col-md-6 mb-3 signUpNickname">
                  {/* <Form.Text muted className="formText">
                    닉네임
                  </Form.Text> */}
                  <label htmlFor="nickname"></label>
                  <input
                    type="text"
                    className="form-control signUpFormInput"
                    id="nickname"
                    name="nickname"
                    ref={nickname}
                    placeholder="닉네임"
                    maxLength="10"
                    required
                    value={currentNickname}
                    onChange={handleNickNameChange}
                  />
                  <div className="invalid-feedback">닉네임을 입력해주세요.</div>
                </div>
              </div>

              <div className="mb-3 signUpRow">
                {/* <Form.Text muted className="formText">
                  비밀번호
                </Form.Text> */}
                <label htmlFor="address"></label>
                <input
                  type="password"
                  className="form-control signUpFormInput"
                  id="password1"
                  name="password1"
                  placeholder="비밀번호"
                  ref={password1}
                  maxLength="20"
                  required
                />
                <div className="invalid-feedback">비밀번호를 입력해주세요.</div>
              </div>

              <div className="mb-3 signUpRow">
                {/* <Form.Text muted className="formText">
                  비밀번호 확인
                </Form.Text> */}
                <label htmlFor="password"></label>
                <input
                  type="password"
                  className="form-control signUpFormInput"
                  id="password2"
                  placeholder="비밀번호 확인"
                  name="password2"
                  ref={password2}
                  maxLength="20"
                  required
                />
                <div className="invalid-feedback">
                  비밀번호를 다시 한 번 입력해주세요.
                </div>
              </div>

              <br />
              <div className="mb-4 signUpBtnDiv">
                <button
                  className="btn btn-primary btn-sm btn-block signUpBtn findBtn"
                  type="submit"
                  onClick={() => {
                    clickUserUpdate();
                  }}
                >
                  수정
                </button>
              </div>
            </form>
          </div>
        </div>

        <div
          className="withdrawal"
          style={{ margin: "40px 0 0 130px", textAlign: "right" }}
        >
          <span onClick={() => clickUserDelete()}>회원 탈퇴</span>
        </div>
      </div>
    </>
  );
};

export default UserUpdateComponent;
```

</div>
</details>

<details>
  <summary><b>LikeList.js ( 관심목록 ) </b></summary>
<div markdown="1">     
  
```javascript
import React, { useState, useEffect, Fragment } from "react";
import styled from "styled-components";
import axios from "axios";
import { NavLink } from "react-router-dom";
import { Link } from "react-router-dom";
import Button from "react-bootstrap/Button";
import Form from "react-bootstrap/Form";
import { FaAngleLeft } from "react-icons/fa";

import LikeCardList from "./LikeCardList";

const LikeContainer = styled.div`
  padding: 0 15px;
  max-height: 100%;
  overflow-y: auto;
  &::-webkit-scrollbar {
    display: none;
  }
`;

const UserBoardWrapper = styled.div`
  display: flex;
  align-items: center;
  margin-bottom: 5px;
  margin-top: 10px;
  flex-direction: column;
`;

const TitleSearchWrap = styled.div`
  flex-direction: row;
  width: 100%;
  margin-bottom: 5px;
  align-items: center;
`;

const LikeList = ({ setMyPageAction }) => {
  const [interestList, setInterestList] = useState([]);

  const getInterestList = () => {
    axios
      .get("/interest/list", {
        params: {
          email: sessionStorage.getItem("email"),
        },
      })
      .then((res) => {
        const { data } = res;
        setInterestList(data);
      })
      .catch((e) => {
        console.error(e);
      });
  };

  useEffect(() => {
    getInterestList();
  }, []);

  return (
    <>
      <div className="inquiryHeader">
        <div
          className="inquiryBack-left"
          onClick={() => {
            setMyPageAction(0);
          }}
        >
          <FaAngleLeft className="inquiryBack-icon" />
        </div>
        <h4>관심목록</h4>
      </div>
      <LikeContainer>
        <UserBoardWrapper>
          {/* <TitleSearchWrap>
            <div className="CommunitySearch">
              <Form className="d-flex">
                <Form.Control
                  type="search"
                  placeholder="검색할 내용을 입력하세요"
                  className="me-1 w-75 searchBar"
                  aria-label="Search"
                />
                <Button
                  className="searchBtn"
                  variant="outline-primary"
                  size="sm"
                >
                  검색
                </Button>
              </Form>
            </div>
          </TitleSearchWrap> */}
          <LikeCardList interestList={interestList} />
        </UserBoardWrapper>
      </LikeContainer>
    </>
  );
};

export default LikeList;
```

</div>
</details>

<details>
  <summary><b>MyReviewList.js ( 내 리뷰 관리 ) </b></summary>
<div markdown="1">     
  
```javascript
import styled from "styled-components";
import React, { useState, useEffect, Fragment } from "react";
import { NavLink } from "react-router-dom";
import Button from "react-bootstrap/Button";
import { FaAngleLeft } from "react-icons/fa";
import ReviewWriteComponent from "../ReviewWriteComponent";
import axios from "axios";
import MyReviewDetail from "./MyReviewDetail";

const ReviewContainer = styled.div`
  width: 100%;
  margin: 0 auto;
  margin-top: -15px;
  padding: 14px;
`;

const ReviewListWrap = styled.ul`
  list-style: none;
  padding: 0;
  margin: 0;
`;

const ReviewTableHeader = styled.li`
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px;
  border-bottom: 2px solid #333;
  font-size: 18px;
  color: #333;
  font-weight: bold;
`;

const ReviewTableContent = styled.li`
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px;
  border-bottom: 1px solid #ddd;
  font-size: 14px;
  cursor: pointer;
`;

const ReviewContent = styled.td`
  word-break: break-all;
  min-width: 150px;
  max-width: 155px;
  margin-left: 50px;
  text-overflow: ellipsis;
  overflow: hidden;
  white-space: nowrap;
`;

const ReviewDate = styled.td`
  margin-right: -10px;
`;

const ReviewCheckbox = styled.input`
  margin-right: 16px;
`;

const ReviewButtonsWrap = styled.div`
  display: flex;
  justify-content: space-evenly;
  margin-top: 20px;
`;

const ReviewList = ({ setMyPageAction, reviewCount }) => {
  const [checkedReviews, setCheckedReviews] = useState([]);

  const handleCheckAll = (e) => {
    if (e.target.checked) {
      const allReviewsIds = reviewdatalist.map((review) => review.id);
      setCheckedReviews(allReviewsIds);
    } else {
      setCheckedReviews([]);
    }
  };

  const handleCheck = (review) => {
    if (checkedReviews.includes(review.id)) {
      setCheckedReviews(checkedReviews.filter((r) => r !== review.id));
    } else {
      setCheckedReviews([...checkedReviews, review.id]);
    }
  };

  const handleDelete = (reviewIds) => {
    axios
      .post("/myreviewdelete", reviewIds)
      .then((res) => {
        myReviewList();
        reviewCount();
      })
      .catch((e) => {
        console.error(e);
      });
  };

  const [myPageReviewAction, setMyPageReviewAction] = useState(0); // 마이 리뷰 액션
  // [액션 0 : 리뷰 리스트] [액션 1 : 리뷰 상세] , [액션 2 : 리뷰 수정]
  const [reviewdatalist, setReviewdatalist] = useState([]);
  const [reviewdata, setReviewdata] = useState([]);

  useEffect(() => {
    myReviewList();
  }, []);

  const myReviewList = () => {
    axios
      .get("/myreviewlist", {
        params: {
          // session의 key(email)값의 value를 가져옴
          writer: sessionStorage.getItem("email"),
        },
      })
      .then((res) => {
        const { data } = res;
        setReviewdatalist(data);
      })
      .catch((e) => {
        console.error(e);
      });
  };

  return (
    <>
      {myPageReviewAction === 0 ? (
        <>
          <div className="inquiryHeader">
            <div
              className="inquiryBack-left"
              onClick={() => {
                setMyPageAction(0);
              }}
            >
              <FaAngleLeft className="inquiryBack-icon" />
            </div>
            <h4>내 리뷰 관리</h4>
          </div>
          {sessionStorage.getItem("email") != null ? (
            reviewdatalist.length !== 0 ? (
              <ReviewContainer>
                {/* <ReviewListHeader>내 리뷰 관리</ReviewListHeader> */}
                <ReviewListWrap>
                  <ReviewTableHeader>
                    <ReviewCheckbox
                      type="checkbox"
                      onChange={handleCheckAll}
                      checked={checkedReviews.length === reviewdatalist.length}
                    />
                    <div className="myreviewcontentbox">업체명</div>
                    <div className="myreviewdatebox">날짜</div>
                  </ReviewTableHeader>

                  {reviewdatalist.map((review) => (
                    <ReviewTableContent key={review.id}>
                      <ReviewCheckbox
                        type="checkbox"
                        checked={checkedReviews.includes(review.id)}
                        onChange={() => handleCheck(review)}
                      />
                      <ReviewContent
                        style={{}}
                        onClick={() => {
                          setReviewdata(review);
                          setMyPageReviewAction(1); // [액션 1 : 리뷰 상세]
                        }}
                      >
                        {review.location.facility_name}
                      </ReviewContent>
                      <ReviewDate>
                        {/* {new Date(review.updatedAt).toISOString().split("T")[0]} */}
                        {review.updatedAt.substring(0, 10).replace("T", " ")}
                      </ReviewDate>
                    </ReviewTableContent>
                  ))}
                </ReviewListWrap>
                <ReviewButtonsWrap>
                  <Button
                    className="mt-2 float-right"
                    variant="primary"
                    size="sm"
                    onClick={() => handleDelete(checkedReviews)}
                  >
                    삭제
                  </Button>
                </ReviewButtonsWrap>
              </ReviewContainer>
            ) : (
              <div className="inquiryNone">작성된 리뷰가 없습니다.</div>
            )
          ) : (
            <>
              <div className="inquiryNone">로그인을 해주세요.</div>
              <NavLink to="/login" style={{ textDecoration: "none" }}>
                <div className="inquiryBox">
                  <button className="inquiryBtn">로그인</button>
                </div>
              </NavLink>
            </>
          )}
        </>
      ) : myPageReviewAction === 1 ? ( // [액션 1 : 리뷰 상세]
        <>
          <div className="inquiryHeader">
            <div
              className="inquiryBack-left"
              onClick={() => {
                setMyPageReviewAction(0);
              }}
            >
              <FaAngleLeft className="inquiryBack-icon" />
            </div>
            <h4>내 리뷰 관리</h4>
          </div>
          {/* <MyReviewDetailPage /> */}
          <MyReviewDetail
            setMyPageReviewAction={setMyPageReviewAction}
            reviewdata={reviewdata}
            handleDelete={handleDelete}
          />
        </>
      ) : (
        // [액션 2 : 리뷰 수정]
        <>
          <div className="inquiryHeader">
            <div
              className="inquiryBack-left"
              onClick={() => {
                setMyPageReviewAction(0);
              }}
            >
              <FaAngleLeft className="inquiryBack-icon" />
            </div>
            <h4>리뷰 수정</h4>
          </div>
          <ReviewWriteComponent setMyPageReviewAction={setMyPageReviewAction} />
        </>
      )}
    </>
  );
};

export default ReviewList;
```

</div>
</details>


<details>
  <summary><b>MyInquiry.js ( 1:1문의 메인 ) </b></summary>
<div markdown="1">

```javascript
import React, { useEffect } from "react";
import MyInquiryMain from "./MyInquiryMain";
import MyInquiryWrite from "./MyInquiryWrite";
import MyInquiryDetail from "./MyInquiryDetail";
import { useState } from "react";
import MyInquiryUpdate from "./MyInquiryUpdate";
import axios from "axios";
import "../../Styles/MyInquiry.css";

const MyInquiry = ({ setMyPageAction, inquiryCount }) => {
  // 1:1 문의 페이지 액션 useState
  // 0 : 문의 리스트 , 1 : 문의 작성 , 2 : 문의 상세 내용 , 3 : 문의 수정
  const [inquiryAction, setInquiryAction] = useState(0);

  // 리스트로 받아온 문의 데이터의 분리를 위한 useState
  const [inquirydata, setInquirydata] = useState({});

  // DB로부터 받아온 데이터 저장 useState
  const [inquirydb, setInquirydb] = useState([]);

  useEffect(() => {
    // 페이지 렌더링시 1회만 문의 리스트 불러오기
    inquirydblist();
  }, []);

  const inquirydblist = () => {
    axios
      .get("/inquirylist", {
        params: {
          // session의 key(email)값의 value를 가져옴
          user: sessionStorage.getItem("email"),
        },
      })
      .then((res) => {
        const { data } = res;
        setInquirydb(data); // 문의 리스트들을 inquirydb 에 저장
      })
      .catch((e) => {
        console.error(e);
      });
  };

  return (
    <>
      {inquiryAction === 0 && ( // 문의 리스트
        <MyInquiryMain
          setInquiryAction={setInquiryAction}
          setInquirydata={setInquirydata}
          inquirydb={inquirydb}
          setMyPageAction={setMyPageAction}
        />
      )}
      {inquiryAction === 1 && ( // 문의 작성
        <MyInquiryWrite
          inquirydblist={inquirydblist}
          setInquiryAction={setInquiryAction}
          inquiryCount={inquiryCount}
        />
      )}
      {inquiryAction === 2 && ( // 문의 상세내용
        <MyInquiryDetail
          inquirydata={inquirydata}
          setInquiryAction={setInquiryAction}
          inquirydblist={inquirydblist}
          inquiryCount={inquiryCount}
        />
      )}
      {inquiryAction === 3 && ( // 문의내용 수정
        <MyInquiryUpdate
          inquirydata={inquirydata}
          setInquiryAction={setInquiryAction}
          inquirydblist={inquirydblist}
          setInquirydata={setInquirydata}
        />
      )}
    </>
  );
};

export default MyInquiry;

```

</div>
</details>


<details>
  <summary><b>MyInquiryMain.js</b></summary>
<div markdown="1">     
  
```javascript
import React from "react";
import { FaAngleLeft } from "react-icons/fa";
import { NavLink } from "react-router-dom";
import "../../Styles/MyInquiry.css";

const MyInquiryMain = ({
  setInquiryAction,
  setInquirydata,
  inquirydb,
  setMyPageAction,
}) => {
  return (
    <>
      <div className="inquiryHeader">
        {/* 뒤로가기 */}
        <div
          className="inquiryBack-left"
          onClick={() => {
            setMyPageAction(0);
          }}
        >
          <FaAngleLeft className="inquiryBack-icon" />
        </div>
        <h4>1:1문의</h4>
      </div>
      <hr className="inquiryhr1" />
      {/* 문의 리스트 */}
      {inquirydb.length !== 0 ? (
        inquirydb.map((a, i) => (
          <div
            className="inquiryMain"
            onClick={() => {
              setInquirydata(a);
              setInquiryAction(2);
            }}
          >
            <div className="inquiryMain1">
              <div className="inquiryTitleEllipsis">
                <b className="inquiryMainTitle">{a.title}</b>
              </div>
              {a.answer_status === "PENDING" ? (
                <div className="inquiryStatus">처리중</div>
              ) : (
                <div className="inquiryStatus">답변완료</div>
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

      <div className="inquiryBox">
        <button
          className="inquiryBtn"
          onClick={() => {
            setInquiryAction(1);
          }}
        >
          문의하기
        </button>
      </div>
    </>
  );
};

export default MyInquiryMain;

```

</div>
</details>


<details>
  <summary><b>MyInquiryWrite.js ( 1:1문의 작성 ) </b></summary>
<div markdown="1">     
  
```javascript
import React, { useState, useRef } from "react";
import "bootstrap/dist/css/bootstrap.css";
import Form from "react-bootstrap/Form";
import axios from "axios";
import { FaAngleLeft } from "react-icons/fa";

const MyInquiryWrite = ({ setInquiryAction, inquirydblist, inquiryCount }) => {
  const titleRef = useRef();
  const contentRef = useRef();

  const [inquiryalert, setInquiryalert] = useState(0);

  const inquirydbwrite = () => {
    if (titleRef.current.value === "" || titleRef.current.value === undefined) {
      setInquiryalert(1);
      titleRef.current.focus();
      return false;
    } else if (
      contentRef.current.value === "" ||
      contentRef.current.value === undefined
    ) {
      setInquiryalert(2);
      contentRef.current.focus();
      return false;
    }
    axios
      .post("/inquirywrite", {
        title: titleRef.current.value,
        content: contentRef.current.value,
        answer_status: "PENDING",
        username: sessionStorage.getItem("email"),
      })
      .then((res) => {
        inquirydblist();
        setInquiryAction(0);
        inquiryCount();
      })
      .catch((e) => {
        console.log(e);
      });
  };

  const inquiryEnter = () => {
    if (titleRef.current.value !== "") {
      contentRef.current.focus();
    } else {
      setInquiryalert(1);
    }
  };

  const inquiryTitleChange = () => {
    if (titleRef.current.value !== "" || titleRef.current.value !== undefined) {
      setInquiryalert(0);
    }
  };

  const inquiryContentChange = () => {
    if (
      contentRef.current.value !== "" ||
      contentRef.current.value !== undefined
    ) {
      setInquiryalert(0);
    }
  };

  const [inquiryWriteLength, setInquiryWriteLength] = useState(0); // 문의 제목 길이
  const [inquiryWriteLength2, setInquiryWriteLength2] = useState(0); // 문의 내용 길이

  return (
    <>
      <div className="inquiryHeader">
        <div
          className="inquiryBack-left"
          onClick={() => {
            setInquiryAction(0);
          }}
        >
          <FaAngleLeft className="inquiryBack-icon" />
        </div>
        <h4>1:1문의</h4>
      </div>
      <div className="writeFormInquiry">
        <Form>
          <Form.Group className="mb-3">
            <Form.Label></Form.Label>
            <Form.Control
              className="writeTitle"
              type="text"
              placeholder="제목"
              ref={titleRef}
              maxLength={30}
              onChange={() => {
                inquiryTitleChange();
                setInquiryWriteLength(titleRef.current.value.length);
              }}
              onKeyDown={(e) => {
                if (e.key === "Enter") {
                  e.preventDefault();
                  inquiryEnter();
                }
              }}
            />
          </Form.Group>
          {inquiryalert === 1 ? (
            <div className="inquiryWriteAlert">
              <p>제목을 입력하세요.</p>
            </div>
          ) : inquiryWriteLength < 30 ? (
            <div className="inquiryWriteTitleLength">
              <div className="inquiryWriteTitleBox">
                <p>{inquiryWriteLength} / 30</p>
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
          <Form.Group className="mb-3 writeFormContent">
            <Form.Label></Form.Label>
            <Form.Control
              as="textarea"
              rows={3}
              placeholder="문의 내용을 입력하세요"
              className="contentForm"
              ref={contentRef}
              maxLength={500}
              style={{ resize: "none" }}
              onChange={() => {
                inquiryContentChange();
                setInquiryWriteLength2(contentRef.current.value.length);
              }}
            />
          </Form.Group>
          {inquiryalert === 2 ? (
            <div className="inquiryWriteAlert">
              <p>내용을 입력하세요.</p>
            </div>
          ) : inquiryWriteLength2 < 500 ? (
            <div className="inquiryWriteTitleLength">
              <div className="inquiryWriteTitleBox">
                <p>{inquiryWriteLength2} / 500</p>
              </div>
            </div>
          ) : (
            <div className="inquiryWriteTitleLength">
              <div className="inquiryWriteTitleBox">
                <p>
                  <span className="inquiryWriteRed">{inquiryWriteLength2}</span>
                  / 500
                </p>
              </div>
            </div>
          )}
        </Form>
      </div>
      <div className="inquiryWriteBox">
        <button
          className="inquiryBtn"
          onClick={() => {
            // 저장 코드 들어감
            inquirydbwrite();
          }}
        >
          작성완료
        </button>
      </div>
    </>
  );
};

export default MyInquiryWrite;
```

</div>
</details>


<details>
  <summary><b>MyInquiryDetail.js ( 1:1문의 내용 ) </b></summary>
<div markdown="1">     
  
```javascript
import React from "react";
import axios from "axios";
import { FaAngleLeft } from "react-icons/fa";

const MyInquiryDetail = ({
  inquirydata,
  setInquiryAction,
  inquirydblist,
  inquiryCount,
}) => {
  //문의 삭제
  const inquiryDelete = () => {
    axios
      .post("/inquirydelete", {
        id: inquirydata.id,
      })
      .then((res) => {
        inquirydblist();
        setInquiryAction(0);
        inquiryCount();
      })
      .catch((e) => {
        console.error(e);
      });
  };

  return (
    <>
      <div className="inquiryHeader">
        {/* 뒤로가기 */}
        <div
          className="inquiryBack-left"
          onClick={() => {
            setInquiryAction(0);
          }}
        >
          <FaAngleLeft className="inquiryBack-icon" />
        </div>
        <h4>1:1문의</h4>
      </div>
      <hr className="inquiryhr1" />
      {/* 문의 상세내용 */}
      <div className="inquiryDetail1">
        <div className="inquiryDetail2">
          <div className="inquiryMainTitleBox">
            <b className="inquiryMainTitle">{inquirydata.title}</b>
          </div>
          <b className="inquiryMainDate">
            {/* {new Date(inquirydata.uploadDate).toISOString().split("T")[0]} */}
            {inquirydata.uploadDate.substring(0, 10).replace("T", " ")}
          </b>
          <br />
          <br />
          <b className="inquiryMainTitle">문의내용</b>
          <div className="inquiryDetailContent">{inquirydata.content}</div>
        </div>
      </div>
      <br />
      <hr className="inquiryhr1" />
      {inquirydata.answer_status === "ANSWERED" ? (
        <>
          <div className="inquiryDetail1">
            <div className="detailSpace">
              <b className="inquiryAnswerTitle">펫토피아 답변</b>
              <br />
              <b className="inquiryMainAnswerDate">
                {/* {new Date(inquirydata.reportDate).toISOString().split("T")[0]} */}
                {inquirydata.reportDate.substring(0, 10).replace("T", " ")}
              </b>
            </div>
            <div className="inquiryDetailContent1">
              {inquirydata.answerContent}
            </div>
          </div>
        </>
      ) : null}
      <br />
      <div className="inquiryDetailBox">
        {inquirydata.answer_status === "PENDING" ? (
          <>
            <button
              className="inquiryBtn"
              onClick={() => {
                setInquiryAction(3);
              }}
            >
              수정
            </button>
            <button
              className="inquiryBtn2"
              onClick={() => {
                if (window.confirm("삭제하시겠습니까?")) {
                  inquiryDelete();
                  setInquiryAction(0);
                }
              }}
            >
              삭제
            </button>
          </>
        ) : (
          <button
            className="inquiryBtn"
            onClick={() => {
              if (window.confirm("삭제하시겠습니까?")) {
                inquiryDelete();
                setInquiryAction(0);
              }
            }}
          >
            삭제
          </button>
        )}
      </div>
    </>
  );
};

export default MyInquiryDetail;

```

</div>
</details>


<details>
  <summary><b>MyInquiryUpdate.js ( 1:1문의 수정 ) </b></summary>
<div markdown="1">     
  
```javascript
import React, { useState, useRef } from "react";
import "bootstrap/dist/css/bootstrap.css";
import Form from "react-bootstrap/Form";
import axios from "axios";
import { FaAngleLeft } from "react-icons/fa";

const MyInquiryUpdate = ({
  inquirydata,
  setInquiryAction,
  inquirydblist,
  setInquirydata,
}) => {
  const titleRef = useRef();
  const contentRef = useRef();

  // 문의 수정
  const inquiryUpdate = () => {
    if (titleRef.current.value === "" || titleRef.current.value === undefined) {
      setInquiryalert1(1);
      titleRef.current.focus();
      return false;
    } else if (
      contentRef.current.value === "" ||
      contentRef.current.value === undefined
    ) {
      setInquiryalert1(2);
      contentRef.current.focus();
      return false;
    }

    axios
      .post("/inquiryupdate", {
        id: inquirydata.id,
        title: titleRef.current.value,
        content: contentRef.current.value,
        answer_status: inquirydata.answer_status,
        username: sessionStorage.getItem("email"),
      })
      .then((res) => {
        inquirydblist();
        setInquirydata(res.data);
        setInquiryAction(2);
      })
      .catch((e) => {
        console.error(e);
      });
  };

  const [inquiryalert1, setInquiryalert1] = useState(0);

  const inquiryEnter = () => {
    if (titleRef.current.value !== "") {
      contentRef.current.focus();
    } else {
      setInquiryalert1(1);
    }
  };

  const inquiryTitleChange = () => {
    if (titleRef.current.value !== "" || titleRef.current.value !== undefined) {
      setInquiryalert1(0);
    }
  };

  const inquiryContentChange = () => {
    if (
      contentRef.current.value !== "" ||
      contentRef.current.value !== undefined
    ) {
      setInquiryalert1(0);
    }
  };

  const [inquiryWriteLength, setInquiryWriteLength] = useState(
    inquirydata.title.length
  ); // 문의 제목 길이 , 초기값 defaultValue
  const [inquiryWriteLength2, setInquiryWriteLength2] = useState(
    inquirydata.content.length
  ); // 문의 내용 길이 초기값 defaultValue

  return (
    <>
      <div className="inquiryHeader">
        {/* 뒤로가기 */}
        <div
          className="inquiryBack-left"
          onClick={() => {
            setInquiryAction(2);
          }}
        >
          <FaAngleLeft className="inquiryBack-icon" />
        </div>
        <h4>1:1문의</h4>
      </div>
      {/* 문의 수정 */}
      <div className="writeFormInquiry">
        <Form>
          <Form.Group className="mb-3">
            <Form.Label></Form.Label>
            <Form.Control
              className="writeTitle"
              type="text"
              placeholder="제목"
              ref={titleRef}
              maxLength={30}
              defaultValue={inquirydata.title}
              onChange={() => {
                inquiryTitleChange();
                setInquiryWriteLength(titleRef.current.value.length);
              }}
              onKeyDown={(e) => {
                if (e.key === "Enter") {
                  e.preventDefault();
                  inquiryEnter();
                }
              }}
            />
          </Form.Group>
          {inquiryalert1 === 1 ? (
            <div className="inquiryWriteAlert">
              <p>제목을 입력하세요.</p>
            </div>
          ) : inquiryWriteLength < 30 ? (
            <div className="inquiryWriteTitleLength">
              <div className="inquiryWriteTitleBox">
                <p>{inquiryWriteLength} / 30</p>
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
          <Form.Group className="mb-3 writeFormContent">
            <Form.Label></Form.Label>
            <Form.Control
              as="textarea"
              rows={3}
              placeholder="문의 내용을 입력하세요"
              className="contentForm"
              ref={contentRef}
              maxLength={500}
              defaultValue={inquirydata.content}
              style={{ resize: "none" }}
              onChange={() => {
                inquiryContentChange();
                setInquiryWriteLength2(contentRef.current.value.length);
              }}
            />
          </Form.Group>
          {inquiryalert1 === 2 ? (
            <div className="inquiryWriteAlert">
              <p>내용을 입력하세요.</p>
            </div>
          ) : inquiryWriteLength2 < 500 ? (
            <div className="inquiryWriteTitleLength">
              <div className="inquiryWriteTitleBox">
                <p>{inquiryWriteLength2} / 500</p>
              </div>
            </div>
          ) : (
            <div className="inquiryWriteTitleLength">
              <div className="inquiryWriteTitleBox">
                <p>
                  <span className="inquiryWriteRed">{inquiryWriteLength2}</span>
                  / 500
                </p>
              </div>
            </div>
          )}
        </Form>
      </div>
      <div className="inquiryUpdateBox">
        <button
          className="inquiryBtn"
          onClick={() => {
            if (window.confirm("수정하시겠습니까?")) {
              inquiryUpdate();
            } else {
              return;
            }
          }}
        >
          수정
        </button>
      </div>
    </>
  );
};

export default MyInquiryUpdate;
```

</div>
</details>
