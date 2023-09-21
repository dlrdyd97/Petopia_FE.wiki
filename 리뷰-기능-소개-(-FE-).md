## ✔️ 리뷰
* 카카오맵 API 연동 ( 마커 , 인포윈도우 , 클러스터러 적용 )
* ``JPA``를 이용하여 DB에 저장된 업체 정보를 가져옴
* 리뷰 별점과 리뷰 개수 출력
* 리뷰 작성 기능 ( 회원 전용 )
* 리뷰 후기 출력 ( 사진 , 별점 포함 )
* 리뷰 후기 사용자 맞춤 정렬 기능 ( 최신 순 , 오랜된순  , 별점 높은 순 , 별점 낮은 순 )
* 신고 기능 ( 회원 전용 )

## 📷 사진
<details>
  <summary><b>리뷰 1 ( 업체 상세정보 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/50c92328-b5eb-4daa-949a-22eaf46af6aa">
</div>
</details>

<details>
  <summary><b>리뷰 2 ( 리뷰 후기 및 정렬 기능 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/f81ad6ea-bf5c-4b4b-af7f-3dec432c5bfd">
</div>
</details>

<details>
  <summary><b>리뷰 3 ( 리뷰 신고 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/9dadbc49-7db5-4c22-948e-c93b4b9dfc2e">
</div>
</details>

<details>
  <summary><b>리뷰 4 ( 리뷰 작성 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/a5fd177d-8c79-40b3-9b20-914eacc6ac73">
</div>
</details>



## 💻 코드
<details>
  <summary><b>ReviewMain.js</b></summary>
<div markdown="1">

```javascript
import React, { useEffect, useState } from "react";
import axios from "axios";
import Header from "../Components/Header.js";
import Footer from "../Components/Footer.js";
import BgLeft from "../Components/BgLeft.js";
import { useNavigate, useParams } from "react-router-dom";
import "../Styles/ReviewMain.css";
import { Map, MapMarker } from "react-kakao-maps-sdk";
import StarRating from "../Components/StarRating.js";
import MapReviewList from "../Components/MapReview/MapReviewList.js";
import MapReviewWrite from "../Components/MapReview/MapReviewWrite.js";
import { FaAngleRight } from "react-icons/fa";

const ReviewMain = () => {
  const navigate = useNavigate();
  const { id } = useParams();
  const [placedata, setPlacedata] = useState({});
  const [reviewlocation, setReviewlocation] = useState({
    // 랜더링시 좌표보다 지도가 먼저 랜더링되어 지도 깨짐현상 방지
    lat: 37.498004414546934,
    lng: 127.02770621963765,
  });
  const [placehomepage, setPlacehomepage] = useState("");
  const [homepageCheck, setHomepageCheck] = useState("");

  // DB로부터 받아온 리뷰 데이터 저장 useState
  const [reviewList, setReviewList] = useState([]);
  const [reviewImgList, setReviewImgList] = useState([]);

  const [ratingScore, setRatingScore] = useState(0); // 리뷰 별점 계산값

  // 0 : 최신순  1 : 오래된순  2 : 별점높은순  3 : 별점낮은순  4 : 사진리뷰만
  const [reviewListState, setReviewListState] = useState(0);

  const getPlace = () => {
    axios
      .get("/getplace", {
        params: { id: id },
      })
      .then((res) => {
        // console.log("데이터 = >", res.data);
        const { data } = res;
        setPlacedata(data);
        setReviewlocation({
          lat: data.lat,
          lng: data.lng,
        });
        setPlacehomepage(res.data.homepage);
        if (res.data.homepage.includes(",")) {
          // db에서 데이터 불러올 때 홈페이지가 여러개인 경우 첫번째 링크만 자르는 작업
          const arraytest = res.data.homepage.split(",");
          setHomepageCheck(arraytest[0]);
        }
      })
      .catch((e) => {
        console.error(e);
      });
  };

  const getPlaceReview = () => {
    axios
      .get("/mapReviewList", {
        params: { id: id, num: reviewListState },
      })
      .then((res) => {
        const { data } = res;
        if (data.length !== 0) {
          const filteredData = data.filter((item) => item.reportStatus === 0); // 신고처리된 리뷰는 포함 X
          setReviewList(filteredData);
        } else {
          setReviewList(data);
        }
        const reviewRatingList = []; // 리뷰 점수
        for (var i = 0; i < data.length; i++) {
          reviewRatingList.push(data[i].rating);
        }
        if (reviewRatingList.length !== 0) {
          // ㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡ 별점 계산 코드 시작 ㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡ
          var j = 0;
          for (var k = 0; k < reviewRatingList.length; k++) {
            j += reviewRatingList[k];
          }
          j = Math.round((j / reviewRatingList.length) * 10) / 10;
          setRatingScore(j);
          // ㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡ 별점 계산 코드 끝 ㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡ
        } else {
          setRatingScore(0);
        }
        axios
          .get("/mapImgList", {
            params: { id: id },
          })
          .then((res) => {
            const { data } = res;
            setReviewImgList(data);
          })
          .catch((e) => {
            console.error(e);
          });
      })
      .catch((e) => {
        console.error(e);
      });
  };

  const [reviewAction, setReviewAction] = useState(0); // 0 : 업체상세 , 1 : 리뷰 리스트 , 2 : 리뷰 작성

  useEffect(() => {
    getPlace();
    getPlaceReview();
  }, [reviewListState]);

  return (
    <>
      <BgLeft />

      <main>
        <Header />
        <section>
          {reviewAction === 0 ? (
            <div className="reviewMapBox">
              <Map // 지도를 표시할 Container
                center={{
                  // 지도의 중심좌표
                  lat: reviewlocation.lat,
                  lng: reviewlocation.lng,
                }}
                style={{
                  // 지도의 크기
                  width: "358px",
                  height: "350px",
                }}
                level={3} // 지도의 확대 레벨
              >
                <MapMarker // 마커를 생성합니다
                  position={{
                    // 마커가 표시될 위치입니다
                    lat: placedata.lat,
                    lng: placedata.lng,
                  }}
                />
              </Map>
            </div>
          ) : null}
          {reviewAction === 0 ? (
            <>
              <div className="reviewMainTitle">
                <span>{placedata.facility_name}</span>
              </div>
              <div className="reviewMainRating">
                <StarRating ratingScore={ratingScore} />
                {reviewList.length !== 0 ? (
                  <b className="reviewMainRatingScore">({ratingScore})</b>
                ) : (
                  <b className="reviewMainRatingScore">(0)</b>
                )}
                <span
                  className="reviewMainCounting"
                  onClick={() => {
                    if (reviewList.length !== 0) {
                      setReviewAction(1);
                    }
                  }}
                >
                  리뷰 {reviewList.length}개
                  <FaAngleRight className="reviewList-icon" />
                </span>
              </div>
            </>
          ) : null}

          {reviewAction === 0 ? (
            <>
              <div className="reviewButtonBox">
                <button
                  className="reviewButtonBox1"
                  onClick={() => {
                    if (reviewList.length !== 0) {
                      setReviewAction(1);
                    }
                  }}
                >
                  리뷰 {reviewList.length}
                </button>
                &nbsp;
                <button
                  className="reviewButtonBox1"
                  onClick={() => {
                    if (sessionStorage.getItem("email") == null) {
                      navigate("/login");
                    } else {
                      setReviewAction(2);
                    }
                  }}
                >
                  리뷰 작성
                </button>
              </div>
              <hr style={{ height: "3px", backgroundColor: "lightgray" }} />
            </>
          ) : null}

          {reviewAction === 0 ? (
            <>
              <div className="reviewMainList">
                <div className="reviewMainListBox">
                  <span className="reviewMainListTitle">반려동물</span>
                  <br />
                  <span className="">{placedata.animal_size_info}</span>
                </div>
                <div className="reviewMainListBox">
                  <span className="reviewMainListTitle">허용공간</span>
                  <br />
                  <span className="">{placedata.indoor_facility_info}</span>
                  <br />
                  <span className="">{placedata.outdoor_facility_info}</span>
                </div>
                <div className="reviewMainListBox">
                  <span className="reviewMainListTitle">특이사항</span>
                  <br />
                  <span className="">{placedata.pet_restriction_info}</span>
                </div>
              </div>
              <hr style={{ height: "3px", backgroundColor: "lightgray" }} />
              <div className="reviewMainInfo">
                <table border={0} className="reviewMainInfoTa">
                  <thead>
                    <tr>
                      <th width={"100px"}>영업정보</th>
                      <td>&nbsp;</td>
                    </tr>
                  </thead>
                  <tbody>
                    <tr>
                      <td width={"100px"}>상호명</td>
                      <td>{placedata.facility_name}</td>
                    </tr>
                    <tr>
                      <td width={"100px"}>주소</td>
                      <td>{placedata.lot_address}</td>
                    </tr>
                    <tr>
                      <td width={"100px"}>전화번호</td>
                      <td>{placedata.phone_number}</td>
                    </tr>
                    <tr>
                      <td width={"100px"}>홈페이지</td>
                      {placehomepage.includes(",") === true ? ( // 홈페이지가 여러개일 경우 첫번째 링크만 가져옴
                        homepageCheck.includes("http") === true ? (
                          <td>
                            <a
                              href={homepageCheck}
                              target="blank"
                              className="reviewMainInfoLink"
                            >
                              바로가기
                            </a>
                          </td>
                        ) : (
                          <td>
                            <a
                              href={"http://" + homepageCheck}
                              target="blank"
                              className="reviewMainInfoLink"
                            >
                              바로가기
                            </a>
                          </td>
                        )
                      ) : placedata.homepage !== "정보없음" ? ( // 홈페이지가 하나일 경우
                        placehomepage.includes("http") === true ? ( // http가 붙어 있는지 확인
                          <td>
                            <a
                              href={placedata.homepage}
                              target="blank"
                              className="reviewMainInfoLink"
                            >
                              바로가기
                            </a>
                          </td>
                        ) : (
                          // http가 붙어있지 않으면 붙임
                          <td>
                            <a
                              href={"http://" + placedata.homepage}
                              target="blank"
                              className="reviewMainInfoLink"
                            >
                              바로가기
                            </a>
                          </td>
                        )
                      ) : (
                        <td>{placedata.homepage}</td>
                      )}
                    </tr>
                    <tr>
                      <td width={"100px"}>영업시간</td>
                      <td>{placedata.operation_time}</td>
                    </tr>
                    <tr>
                      <td width={"100px"}>휴무일</td>
                      <td>{placedata.holiday}</td>
                    </tr>
                    <tr>
                      <td width={"100px"}>주차여부</td>
                      <td>{placedata.parking_info}</td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </>
          ) : reviewAction === 1 ? (
            <MapReviewList
              setReviewAction={setReviewAction}
              placedata={placedata}
              reviewList={reviewList}
              ratingScore={ratingScore}
              reviewImgList={reviewImgList}
              setReviewListState={setReviewListState}
              getPlaceReview={getPlaceReview}
              reviewListState={reviewListState}
            />
          ) : reviewAction === 2 ? (
            <MapReviewWrite
              setReviewAction={setReviewAction}
              placedata={placedata}
              getPlaceReview={getPlaceReview}
            />
          ) : null}
        </section>
        <Footer />
      </main>
    </>
  );
};

export default ReviewMain;

```

</div>
</details>


<details>
  <summary><b>ReviewWrite.js</b></summary>
<div markdown="1">     
  
```javascript
import React from "react";
import Header from "../Components/Header.js";
import Footer from "../Components/Footer.js";
import BgLeft from "../Components/BgLeft.js";
import ReviewWriteComponent from "../Components/ReviewWriteComponent";

const ReviewWrite = () => {
  return (
    <>
      <BgLeft />

      <main className="RouteTripSection">
        <Header />
        <section>
          <ReviewWriteComponent />
        </section>
        <Footer />
      </main>
    </>
  );
};

export default ReviewWrite;

```

</div>
</details>


<details>
  <summary><b>ReviewWriteComponent.js</b></summary>
<div markdown="1">     
  
```javascript
import React, { useState, useRef, useEffect } from "react";
import RatingSection from "./RatingSection";
import Form from "react-bootstrap/Form";
import "../Styles/Review.css";
import { BsTrash3 } from "react-icons/bs";
import ListGroup from "react-bootstrap/ListGroup";
import Button from "react-bootstrap/Button";
import axios from "axios";

const ReviewWriteComponent = () => {
  const [selectedOption, setSelectedOption] = useState("0"); // 3. 리뷰 종류(1 : 병원, 2 : 음식점/카페, 3 : 숙박, 4 : 기타)

  const handleOptionChange = (e) => {
    const selectedValue = e.target.value;
    setSelectedOption(selectedOption === selectedValue ? "" : selectedValue); // 선택된 값을 상태에 저장
  };

  // ratingIndex = 받을 평점
  const [ratingIndex, setRatingIndex] = useState(0); // 1. 리뷰 점수

  // 4. 비용
  const medicalCost = useRef(); // 진료비
  const surgeryCost = useRef(); // 수술비
  const totalCost = useRef(); // 총 비용

  const [compareOption, setCompareOption] = useState("0"); // 2. 가격 대비(1 : 저렴한 편, 2 : 보통, 3 : 비싼 편)

  useEffect(() => {
    // ratingIndex 값이 변경될 때마다 실행
    console.log(sessionStorage.getItem("email"));
  }, [ratingIndex, compareOption]);

  const handleConpareOptionChange = (e) => {
    setCompareOption(e.target.value); // 선택된 값을 상태에 저장
    console.log(compareOption);
  };

  const handleUploadClick = () => {
    if (ratingIndex === 0) {
      alert("리뷰 점수를 선택해 주세요.");
    } else if (compareOption === "0") {
      alert("가격 대비를 선택해 주세요.");
    } else if (selectedOption === "0") {
      alert("리뷰 종류를 선택해 주세요.");
    } else if (
      totalCost.current.value === "" ||
      totalCost.current.value === undefined
    ) {
      alert("총 비용을 입력해 주세요.");
    } else if (totalCost.current.value < 0) {
      alert("총 비용은 0 원 이상으로 입력해 주세요.");
    } else if (selectedOption === "1" && medicalCost.current.value < 0) {
      alert("진료비는 0 원 이상으로 입력해 주세요.");
    } else if (selectedOption === "1" && surgeryCost.current.value < 0) {
      alert("수술비는 0 원 이상으로 입력해 주세요.");
    } else {
      consoleUpWrite();
    }
  };

  // 글 쓰기 컴포넌트 -----------------------------------------------------------------

  const [selectedFiles, setSelectedFiles] = useState([]);

  const inputRef = useRef(null);

  const reviewWriteContentTextArea = useRef();
  const [reviewWriteContentText, setReviewWriteContentText] = useState(0); // 리뷰 글자수

  const handleFileInputChange = (event) => {
    setSelectedFiles([...selectedFiles, ...event.target.files]);
  };

  const handleRemoveImage = (index) => {
    const newFiles = [...selectedFiles];
    newFiles.splice(index, 1);
    setSelectedFiles(newFiles);
  };

  const handleClick = () => {
    inputRef.current.click();
  };

  const consoleUpWrite = () => {
    if (
      reviewWriteContentTextArea.current.value === null ||
      reviewWriteContentTextArea.current.value === "" ||
      reviewWriteContentTextArea.current.value === undefined
    ) {
      alert("리뷰 내용을 입력해 주세요.");
    } else if (selectedFiles.length === 0) {
      alert("리뷰 사진을 한 장 이상 업로드 해주세요.");
    } else {
      console.log(
        "writer : " +
          sessionStorage.getItem("email") +
          "\n" +
          "rating : " +
          ratingIndex +
          "\n" +
          "content : " +
          reviewWriteContentTextArea.current.value +
          "\n" +
          "cost : " +
          totalCost.current.value +
          "\n" +
          "location : " +
          "{ id: 1 }" +
          "\n" +
          "priceType : " +
          selectedOption +
          "\n" +
          "priceLevel : " +
          compareOption
      );
      uploadReview();
    }
  };

  const [boardid, setBoardid] = useState("");

  const uploadReview = () => {
    axios
      .post("/review/write", {
        writer: { email: sessionStorage.getItem("email") },
        rating: ratingIndex,
        content: reviewWriteContentTextArea.current.value,
        cost: totalCost.current.value,
        location: { id: 2 },
        priceType: selectedOption,
        priceLevel: compareOption,
      })
      .then((res) => {
        setBoardid(res.data);
        console.log(res.data);
      })
      .catch((err) => {
        console.log(err);
      })
      .then(() => {
        uploadimgs();
      });
  };

  const uploadimgs = () => {
    const formData = new FormData();
    selectedFiles.forEach((file) => {
      formData.append("uploadfiles", file);
    });

    axios
      .post("/review/uploadfiles", formData)
      .then((res) => {
        //console.log(boardid);
      })
      .catch((e) => {
        console.error(e);
      });
  };

  // ---------------------------------------------------------------------------------

  return (
    <>
      <p className="reviewRatingP">리뷰 작성</p>
      <div className="signUpForm reviewWriteForm">
        <p className="reviewTd">리뷰 점수</p>
        <div className="reviewRatingComponent">
          <RatingSection
            ratingIndex={ratingIndex}
            setRatingIndex={setRatingIndex}
          />
        </div>

        <Form className="mb-3 reviewWriteRadioBoxDiv">
          <div className="">
            <p className="reviewWriteRadioBoxP reviewTd">가격 대비</p>
            <div>
              <Form.Check
                inline
                label="저렴한 편이에요"
                type="radio"
                name="radiogroup1"
                id="radioBox1"
                value="CHEAP"
                checked={compareOption === "CHEAP"} // 첫 번째 옵션이 선택되었을 때 checked 값은 true
                onChange={handleConpareOptionChange}
                className="reviewWriteCompareOptionForm"
              />
              <Form.Check
                inline
                label="보통이에요"
                type="radio"
                name="radiogroup2"
                id="radioBox2"
                value="MODERATE"
                checked={compareOption === "MODERATE"} //
                onChange={handleConpareOptionChange}
                className="reviewWriteCompareOptionForm"
              />
              <Form.Check
                inline
                label="비싼 편이에요"
                type="radio"
                name="radiogroup3"
                id="radioBox3"
                value="EXPENSIVE"
                checked={compareOption === "EXPENSIVE"} //
                onChange={handleConpareOptionChange}
                className="reviewWriteCompareOptionForm"
              />
            </div>
          </div>
        </Form>

        <p className="reviewTd">리뷰 종류</p>
        <div className=" reviewWriteCheckBoxDiv">
          <div className="mb-3">
            <Form>
              <Form.Check
                inline
                label="병원"
                type="checkbox"
                name="checkgroup1"
                id="checkBox1"
                value="HOSPITAL"
                checked={selectedOption === "HOSPITAL"} // 첫 번째 옵션이 선택되었을 때 checked 값은 true
                onChange={handleOptionChange}
              />
              <Form.Check
                inline
                label="음식점/카페"
                type="checkbox"
                name="checkgroup2"
                id="checkBox2"
                value="FOOD_CAFE"
                checked={selectedOption === "FOOD_CAFE"} //
                onChange={handleOptionChange}
              />
              <Form.Check
                inline
                label="숙박"
                type="checkbox"
                name="checkgroup3"
                id="checkBox3"
                value="ACCOMMODATION"
                checked={selectedOption === "ACCOMMODATION"} //
                onChange={handleOptionChange}
              />
              <Form.Check
                inline
                label="기타"
                type="checkbox"
                name="checkgroup4"
                id="checkBox4"
                value="ETC"
                checked={selectedOption === "ETC"} //
                onChange={handleOptionChange}
              />
            </Form>
          </div>
        </div>

        <div>
          {selectedOption === "HOSPITAL" ? (
            <div>
              <table className="reviewWriteTable">
                <tr>
                  <td className="reviewTd">진료비</td>
                  <td>
                    <Form.Control
                      className="writeTitle reportReasonWrite reviewCostInputFormControl"
                      type="number"
                      placeholder="(원)"
                      name="reportReasonContent"
                      ref={medicalCost}
                    />
                  </td>
                </tr>
                <tr>
                  <td className="reviewTd">수술비</td>
                  <td>
                    <Form.Control
                      className="writeTitle reportReasonWrite reviewCostInputFormControl"
                      type="number"
                      placeholder="(원)"
                      name="reportReasonContent"
                      ref={surgeryCost}
                    />
                  </td>
                </tr>
                <tr>
                  <td className="reviewTd">총 비용</td>
                  <td>
                    <Form.Control
                      className="writeTitle reportReasonWrite reviewCostInputFormControl"
                      type="number"
                      placeholder="&nbsp;&nbsp;* 필수 입력 &nbsp;(원)"
                      name="reportReasonContent"
                      ref={totalCost}
                      required
                    />
                  </td>
                </tr>
              </table>
            </div>
          ) : (
            <div>
              <table className="reviewWriteTable">
                <tr>
                  <td>
                    <Form.Control
                      className="writeTitle reportReasonWrite reviewCostInputFormControl"
                      type="hidden"
                      placeholder="(원)"
                      name="reportReasonContent"
                      ref={medicalCost}
                    />
                  </td>
                </tr>
                <tr>
                  <td>
                    <Form.Control
                      className="writeTitle reportReasonWrite reviewCostInputFormControl"
                      type="hidden"
                      placeholder="(원)"
                      name="reportReasonContent"
                      ref={surgeryCost}
                    />
                  </td>
                </tr>

                <tr>
                  <td className="reviewTd">총 비용</td>
                  <td>
                    <div>
                      <Form.Control
                        className="writeTitle reportReasonWrite reviewCostInputFormControl"
                        type="number"
                        placeholder="&nbsp;* 필수 입력 &nbsp;(원)"
                        name="reportReasonContent"
                        ref={totalCost}
                        required
                      />
                    </div>
                  </td>
                </tr>
              </table>
              {/* <div className="whiteSpace"></div> */}
            </div>
          )}
        </div>

        {/* 글쓰기 컴포넌트 -----------------------------------------------------------------------------------*/}
        <div className="reviewWriteContentForm">
          <Form>
            <Form.Group className="mb-3 writeFormContent">
              <Form.Label></Form.Label>
              <Form.Control
                as="textarea"
                rows={3}
                placeholder="리뷰를 입력해 주세요."
                className="contentForm reviewContentForm"
                ref={reviewWriteContentTextArea}
                maxLength={500}
                onChange={() => {
                  setReviewWriteContentText(
                    reviewWriteContentTextArea.current.value.length
                  );
                }}
              />
            </Form.Group>
          </Form>
          <p className="reviewWriteContentTextP">
            {reviewWriteContentText}/500
          </p>
        </div>
      </div>

      {/* <div className="whiteSpace"></div>  --------------------------------------------------- white space */}
      <div className="boardWriteDiv">
        {/* <BoardWrite /> */}

        <div className="reviewWriteBtnsDiv">
          <div>
            <div className="uploadBtn">
              <Button
                variant="outline-secondary"
                className=""
                onClick={handleClick}
              >
                <img className="uploadBtnImg" src="img/uploading.png" alt="" />
              </Button>
            </div>

            <input
              className="uploadInput"
              type="file"
              multiple
              onChange={handleFileInputChange}
              ref={inputRef}
            />
          </div>

          <div className="uploadImgDiv reviewWriteUploadImgDiv">
            <ListGroup>
              {selectedFiles.map((file, index) => (
                <ListGroup.Item className="listGroupItem" id="listGroupItemId">
                  <div key={index}>
                    <img
                      className="uploadImg"
                      src={URL.createObjectURL(file)}
                      alt={`${file.name}`}
                    />
                    <p className="imgTitle">{file.name}</p>
                    <div className="imgDeleteBtnDiv">
                      <button
                        className="imgDeleteBtn"
                        onClick={() => handleRemoveImage(index)}
                      >
                        <BsTrash3 />
                      </button>
                    </div>
                  </div>
                </ListGroup.Item>
              ))}
            </ListGroup>
          </div>
          <div className="btns">
            <button
              className="btn btn-sm btn-outline-primary submit reviewWriteSubmit"
              onClick={handleUploadClick}
            >
              작성 완료
            </button>
            {/* <button
              type="button"
              className="btn btn-sm btn-outline-primary boardListBtn"
            >
              글목록
            </button> */}
          </div>
        </div>
      </div>
    </>
  );
};
export default ReviewWriteComponent;

```

</div>
</details>


<details>
  <summary><b>StarRating.js</b></summary>
<div markdown="1">     
  
```javascript
import styled from "styled-components";
import { useState, useEffect } from "react";

const StarRating = ({ ratingScore }) => {
  const AVR_RATE = ratingScore; // 별점 계산 식 들어가는 자리
  const STAR_IDX_ARR = ["first", "second", "third", "fourth", "last"];
  const [ratesResArr, setRatesResArr] = useState([0, 0, 0, 0, 0]);
  const calcStarRates = () => {
    let tempStarRatesArr = [0, 0, 0, 0, 0];
    let starVerScore = (AVR_RATE * 70) / 5;
    let idx = 0;
    while (starVerScore > 14) {
      tempStarRatesArr[idx] = 14;
      idx += 1;
      starVerScore -= 14;
    }
    tempStarRatesArr[idx] = starVerScore;
    return tempStarRatesArr;
  };
  useEffect(() => {
    setRatesResArr(calcStarRates);
  }, [ratingScore]);
  return (
    <StarRateWrap>
      {STAR_IDX_ARR.map((item, idx) => {
        return (
          <span className="star_icon" key={`${item}_${idx}`}>
            <svg
              xmlns="http://www.w3.org/2000/svg"
              width="20"
              height="19"
              viewBox="0 0 14 13"
              fill="#cacaca"
            >
              <clipPath id={`${item}StarClip`}>
                <rect width={`${ratesResArr[idx]}`} height="19" />
              </clipPath>
              <path
                id={`${item}Star`}
                d="M9,2l2.163,4.279L16,6.969,12.5,10.3l.826,4.7L9,12.779,4.674,15,5.5,10.3,2,6.969l4.837-.69Z"
                transform="translate(-2 -2)"
              />
              <use
                clipPath={`url(#${item}StarClip)`}
                href={`#${item}Star`}
                fill="#537fe7"
              />
            </svg>
          </span>
        );
      })}
    </StarRateWrap>
  );
};

export default StarRating;

const StarRateWrap = styled.span`
  align-items: center;
  width: 100%;
  .star_icon {
    display: inline;
    margin-right: 3px;
  }
`;

```

</div>
</details>


<details>
  <summary><b>MapReviewList.js</b></summary>
<div markdown="1">     
  
```javascript
import React, { useEffect, useState } from "react";
import StarRating from "../StarRating.js";
import StarRating1 from "../StarRating1.js";
import { FaAngleLeft } from "react-icons/fa";
import "../../Styles/ReviewList.css";
import MapReviewSlider from "./MapReviewSlider.js";
import Form from "react-bootstrap/Form";
import Button from "react-bootstrap/Button";
import axios from "axios";
import ReportModalCopy from "../../Modal/ReportModalCopy.js";

const MapReviewList = ({
  setReviewAction,
  placedata,
  reviewList,
  ratingScore,
  reviewImgList,
  setReviewListState,
  getPlaceReview,
  reviewListState,
}) => {
  const reviewDelete = (reviewIds) => {
    const delete1 = [reviewIds];

    axios
      .post("/myreviewdelete", delete1)
      .then((res) => {
        getPlaceReview();
      })
      .catch((e) => {
        console.error(e);
      });
  };

  useEffect(() => {
    getPlaceReview();
    setReviewListState(0);
  }, []);

  // ㅡㅡㅡ 모달창 카피본 ㅡㅡㅡ

  const [modalOpen, setModalOpen] = useState(false);

  const openModal = () => {
    setModalOpen(true);
  };
  const closeModal = () => {
    setModalOpen(false);
  };

  // ㅡㅡㅡ 모달창 카피본 ㅡㅡㅡ

  const [reviewid, setReviewid] = useState(0);

  return (
    <>
      <ReportModalCopy
        open={modalOpen}
        reviewid={reviewid}
        close={() => {
          closeModal();
        }}
        header="게시글 신고"
        // id={boardid}
      ></ReportModalCopy>
      <div className="reviewListTitle">
        <span>{placedata.facility_name}</span>
        <div
          className="reviewListBack"
          onClick={() => {
            setReviewAction(0);
          }}
        >
          <FaAngleLeft className="inquiryBack-icon" />
        </div>
        <div className="reviewListRating">
          <StarRating ratingScore={ratingScore} />
          <b className="reviewMainRatingScore">({ratingScore})</b>
        </div>
      </div>
      <hr style={{ height: "3px", backgroundColor: "lightgray" }} />
      <Form.Select
        className="reviewListSelectBox"
        aria-label="Default select example"
        size="sm"
        onChange={(e) => {
          setReviewListState(e.target.value);
        }}
      >
        <option value="0">최신순</option>
        <option value="1">오래된순</option>
        <option value="2">별점 높은 순</option>
        <option value="3">별점 낮은 순</option>
      </Form.Select>
      {/* 반복문 */}
      {reviewList.map((review, index) => (
        <React.Fragment>
          <div className="reviewListMain" key={index}>
            <div className="reviewListReport">
              {sessionStorage.getItem("email") !== null ? (
                <Button
                  className="btm-sm reportBtn"
                  variant="outline-danger"
                  style={{ padding: "4px 0px 3px 0px", fontSize: "10px" }}
                  onClick={() => {
                    setReviewid(review.id);
                    openModal();
                    console.log("콘솔값", review);
                  }}
                >
                  🚨신고
                </Button>
              ) : null}
            </div>
            {sessionStorage.getItem("email") === review.writer.email ||
            sessionStorage.getItem("email") === "admin@admin.com" ? (
              <div className="reviewListDelete">
                <Button
                  className="btm-sm reportBtn"
                  variant="outline-secondary"
                  style={{ padding: "4px 0px 3px 0px", fontSize: "10px" }}
                  onClick={() => {
                    if (window.confirm("삭제하시겠습니까?")) {
                      reviewDelete(review.id);
                    }
                  }}
                >
                  삭제
                </Button>
              </div>
            ) : null}
            <div className="reviewListMainHeader">
              <span className="reviewListName">
                {review.writer.nickname.length <= 2 ? (
                  <>
                    {review.writer.nickname.substr(
                      0,
                      review.writer.nickname.length - 1
                    ) + "*".repeat(1)}
                  </>
                ) : (
                  <>
                    {review.writer.nickname.substr(
                      0,
                      review.writer.nickname.length - 2
                    ) + "*".repeat(2)}
                  </>
                )}
                &nbsp;&nbsp;&nbsp;
                {/* {new Date(review.updatedAt).toISOString().split("T")[0]} */}
                {review.updatedAt.substring(0, 10).replace("T", " ")}
              </span>
            </div>
            <div className="reviewListStar">
              <StarRating1
                className="test13"
                score={review.rating}
                index={index}
              />
              <span className="reviewListScore">{review.rating}.0</span>
            </div>
            {review.location.category3 === "동물병원" ? (
              <div className="reviewListCost">
                <div className="reviewListCost2">
                  <span className="reviewListMedical">
                    진료비
                    <br />
                    {review.medicalCost
                      .toString()
                      .replace(/\B(?=(\d{3})+(?!\d))/g, ",")}
                    원
                  </span>
                </div>
                <div className="reviewListCost2">
                  <span className="reviewListMedical">
                    수술비
                    <br />
                    {review.surgeryCost
                      .toString()
                      .replace(/\B(?=(\d{3})+(?!\d))/g, ",")}
                    원
                  </span>
                </div>
                <div className="reviewListCost2">
                  <span className="reviewListMedical">
                    총 비용
                    <br />
                    {review.cost
                      .toString()
                      .replace(/\B(?=(\d{3})+(?!\d))/g, ",")}
                    원
                  </span>
                </div>
              </div>
            ) : (
              <div className="reviewListCost3">
                <span className="reviewListMedical">
                  총 비용 :&nbsp;
                  {review.cost.toString().replace(/\B(?=(\d{3})+(?!\d))/g, ",")}
                  원
                </span>
              </div>
            )}
            <div>
              <div className="reviewListImgBox">
                {reviewImgList.filter((item) => item.review.id === review.id)
                  .length !== 0 ? (
                  reviewImgList.filter((item) => item.review.id === review.id)
                    .length === 1 ? (
                    <>
                      <div className="reviewListImg1">
                        <img
                          className="reviewListImg2"
                          src={
                            process.env.PUBLIC_URL +
                            "/uploadimgs/" +
                            reviewImgList.filter(
                              (item) => item.review.id === review.id
                            )[0].imageUrl
                          }
                          alt="이미지"
                          style={{ objectFit: "contain" }}
                        />
                      </div>
                    </>
                  ) : (
                    <>
                      <MapReviewSlider
                        review={review}
                        reviewImgList={reviewImgList}
                        reviewListState={reviewListState}
                      />
                    </>
                  )
                ) : null}
              </div>
              <div className="reviewListContentBox">
                <span className="reviewListContent">{review.content}</span>
                <br />
                <br />
                <span className="reviewListPrice">
                  가격 대비 : {review.priceLevel === "CHEAP" ? "저렴해요" : ""}
                  {review.priceLevel === "MODERATE" ? "보통이에요" : ""}
                  {review.priceLevel === "EXPENSIVE" ? "비싸요" : ""}
                </span>
              </div>
            </div>
          </div>
          <hr style={{ height: "3px", backgroundColor: "lightgray" }} />
        </React.Fragment>
      ))}
    </>
  );
};

export default MapReviewList;

```

</div>
</details>

<details>
  <summary><b>MapReviewSlider.js ( 리뷰 이미지 )</b></summary>
<div markdown="1">     
  
```javascript
import React, { useEffect, useState } from "react";
import Slider from "react-slick";

const MapReviewSlider = ({ review, reviewImgList, reviewListState }) => {
  const [currentSlide, setCurrentSlide] = useState(0);

  const handleSlideChange = (oldIndex, newIndex) => {
    setCurrentSlide(newIndex);
  };

  const [reviewImgUrl, setReviewImgUrl] = useState([]);

  useEffect(() => {
    setReviewImgUrl(
      reviewImgList.filter((item) => item.review.id === review.id)
    );
    setCurrentSlide(0);
  }, [reviewImgList]);

  return (
    <>
      <div className="reviewSlideBox">
        <Slider arrows={false} beforeChange={handleSlideChange}>
          {reviewImgUrl.map((data, i) => (
            <React.Fragment key={i}>
              <div className="reviewListImg1">
                <img
                  className="reviewListImg2"
                  src={process.env.PUBLIC_URL + "/uploadimgs/" + data.imageUrl}
                  alt="이미지"
                  style={{ objectFit: "contain" }}
                />
              </div>
            </React.Fragment>
          ))}
        </Slider>
        <div className="reviewImgNum">
          {currentSlide + 1}/{reviewImgUrl.length}
        </div>
      </div>
    </>
  );
};

export default MapReviewSlider;

```

</div>
</details>

<details>
  <summary><b>ReviewImgRepository.java</b></summary>
<div markdown="1">     
  
```java

public interface ReviewImgRepository extends JpaRepository<ReviewImgDTO, Long> {

	void deleteAllByReview(MapReviewDTO review);

	List<ReviewImgDTO> findByReview(MapReviewDTO dto);

	void deleteByReview_id(Long review_id);

}
```

</div>
</details>




