
<div>
  <table style="table-layout: fixed; width: 100%; border-collapse: collapse;">
    <thead>
      <tr>
        <th style="width: 4%; word-break: break-word;">도메인</th>
        <th style="width: 10%; word-break: break-word;">API</th>
        <th style="width: 30%; word-break: break-word;">Request</th>
        <th style="width: 30%; word-break: break-word;">Response</th>
        <th style="width: 20%; word-break: break-word;">권한</th>
        <th style="width: 5%; word-break: break-word;">토큰</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td>허브</td>
    <td>POST: /api/hubs</td>
    <td>{   &quot;managerId&quot;: 2,   &quot;name&quot;: &quot;서울특별시 센터&quot;,   &quot;address&quot;: &quot;서울특별시 송파구 송파대로 55&quot;,   &quot;latitude&quot;: &quot;37.514575&quot;,   &quot;longitude&quot;: &quot;127.106623&quot; }</td>
    <td>{     &quot;message&quot; : &quot;&quot; // 응답 메세지      &quot;code&quot; : 123 // 응답 코드      &quot;data&quot; : {       &quot;hubId&quot;: uuid       &quot;name&quot;: &quot;서울특별시 센터&quot;,       &quot;address&quot;: &quot;서울특별시 송파구 송파대로 55&quot;,       &quot;latitude&quot;: &quot;37.514575&quot;,       &quot;longitude&quot;: &quot;127.106623&quot;     } }</td>
    <td>마스터 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>허브</td>
    <td>GET: /api/hubs/{hubId}</td>
    <td></td>
    <td>{     &quot;message&quot; : &quot;&quot; // 응답 메세지      &quot;code&quot; : 123 // 응답 코드      &quot;data&quot; : {       &quot;id&quot;: uuid,       &quot;managerId&quot;: uuid,       &quot;name&quot;: &quot;서울특별시 센터&quot;,       &quot;address&quot;: &quot;서울특별시 송파구 송파대로 55&quot;,       &quot;latitude&quot;: &quot;37.514575&quot;,       &quot;longitude&quot;: &quot;127.106623&quot;,       &quot;createBy&quot;: 1,       &quot;createAt&quot;: &quot;2023-03-10T20:50:00&quot;     } }</td>
    <td>비회원</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>허브</td>
    <td>GET: /api/hubs</td>
    <td>?page=1&amp;size=30&amp;sort=createdAt,asc&amp;search=서울</td>
    <td>{     &quot;message&quot; : &quot;&quot; // 응답 메세지      &quot;code&quot; : 123 // 응답 코드      &quot;data&quot; : {     &quot;totalPages&quot;: 1,     &quot;totalElements&quot;: 5,     &quot;size&quot;: 5,     &quot;content&quot;: [             {               &quot;id&quot;: uuid,               &quot;managerId&quot;: uuid,               &quot;name&quot;: &quot;서울특별시 센터&quot;,               &quot;address&quot;: &quot;서울특별시 송파구 송파대로 55&quot;,               &quot;latitude&quot;: &quot;37.514575&quot;,               &quot;longitude&quot;: &quot;127.106623&quot;,               &quot;createBy&quot;: 1,               &quot;createAt&quot;: &quot;2023-03-10T20:50:00&quot;             }     ],     &quot;number&quot;: 0,   &quot;first&quot;: true,   &quot;last&quot;: true,   &quot;empty&quot;: false }</td>
    <td>비회원</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>허브</td>
    <td>PATCH: /api/hubs/{hubId}</td>
    <td>{   &quot;name&quot;: &quot;서울특별시 센터&quot;,   &quot;address&quot;: &quot;서울특별시 송파구 송파대로 55&quot;,   &quot;latitude&quot;: &quot;37.514575&quot;,   &quot;longitude&quot;: &quot;127.106623&quot; }</td>
    <td>{     &quot;message&quot; : &quot;&quot; // 응답 메세지      &quot;code&quot; : 123 // 응답 코드      &quot;data&quot; : {          &quot;hubId&quot;: {uuid}       &quot;name&quot;: &quot;서울특별시 센터&quot;,       &quot;address&quot;: &quot;서울특별시 송파구 송파대로 55&quot;,       &quot;latitude&quot;: &quot;37.514575&quot;,       &quot;longitude&quot;: &quot;127.106623&quot;     } }</td>
    <td>마스터 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>허브</td>
    <td>DELETE: /api/hubs/{hubId}</td>
    <td></td>
    <td>{   &quot;message&quot;: &quot;허브가 성공적으로 삭제되었습니다.&quot;,   &quot;code&quot;: 200,   &quot;data&quot;: {     &quot;id&quot;: &quot;UUID&quot;,     &quot;deletedAt&quot;: &quot;2025-03-13T15:00:00Z&quot;,     &quot;deletedBy&quot;: 123456   } }</td>
    <td>마스터 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>허브</td>
    <td>GET: /internal/hubs/paths</td>
    <td>?source_hub_id=e3170ad0-f5fd-4d22-86ea-6e3eea12a860&amp;destination_hub_id=2f7af728-1770-403f-beb7-302a71756a14</td>
    <td>{   &quot;message&quot;: &quot;OK&quot;,   &quot;code&quot;: 200,   &quot;data&quot;: {     &quot;paths&quot;: [       {         &quot;sourceHubId&quot;: &quot;e3170ad0-f5fd-4d22-86ea-6e3eea12a860&quot;,         &quot;destinationHubId&quot;: &quot;a99f4e13-432c-4e26-a6b4-fdc7d2ed5144&quot;,         &quot;distanceM&quot;: 52256,         &quot;durationMin&quot;: 50       },…     ]   } }</td>
    <td>마스터 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>허브</td>
    <td>GET: /internal/hubs</td>
    <td>?hubs=ab466b9f-1a1f-480e-a43d-7b466fd94cf3,85f02000-6bc6-4210-88a6-c0f6998072dd&amp;hub-manager-id=?</td>
    <td>{     &quot;message&quot;: &quot;OK&quot;,     &quot;code&quot;: 200,     &quot;data&quot;: {         &quot;hubInfos&quot;: [             {                 &quot;id&quot;: &quot;85f02000-6bc6-4210-88a6-c0f6998072dd&quot;,                 &quot;managerId&quot;: 1,                 &quot;name&quot;: &quot;대구광역시 센터&quot;,                 &quot;address&quot;: &quot;대구 북구 태평로 161&quot;,                 &quot;latitude&quot;: &quot;35.87604275518246&quot;,                 &quot;longitude&quot;: &quot;128.5913013539383&quot;,                 &quot;createdBy&quot;: null,                 &quot;createdAt&quot;: null             },             {                 &quot;id&quot;: &quot;ab466b9f-1a1f-480e-a43d-7b466fd94cf3&quot;,                 …             }         ]     } }</td>
    <td></td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>허브</td>
    <td>GET: /internal/hubs</td>
    <td>?hubManagerId=1</td>
    <td>{     &quot;message&quot;: &quot;OK&quot;,     &quot;code&quot;: 200,     &quot;data&quot;: {         &quot;hubInfos&quot;: [             {                 &quot;id&quot;: &quot;85f02000-6bc6-4210-88a6-c0f6998072dd&quot;,                 &quot;managerId&quot;: 1,                 &quot;name&quot;: &quot;대구광역시 센터&quot;,                 &quot;address&quot;: &quot;대구 북구 태평로 161&quot;,                 &quot;latitude&quot;: &quot;35.87604275518246&quot;,                 &quot;longitude&quot;: &quot;128.5913013539383&quot;,                 &quot;createdBy&quot;: null,                 &quot;createdAt&quot;: null             },             {                 &quot;id&quot;: &quot;ab466b9f-1a1f-480e-a43d-7b466fd94cf3&quot;,                 …             }         ]     } }</td>
    <td></td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>업체</td>
    <td>GET: /api/companies</td>
    <td></td>
    <td>{   &quot;message&quot;: &quot;OK&quot;,   &quot;code&quot;: 200,   &quot;data&quot;: {     &quot;contents&quot;: [       {         &quot;id&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,         &quot;hubId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,         &quot;managerId&quot;: 6,         &quot;name&quot;: &quot;야채도매상&quot;,         &quot;contact&quot;: &quot;010-0000-0000&quot;,         &quot;address&quot;: &quot;야채도매상 주소지&quot;,         &quot;type&quot;: &quot;SUPPLIER&quot;,         &quot;createdAt&quot;: &quot;2025-03-21T07:43:53.169108&quot;,         &quot;updatedAt&quot;: &quot;2025-03-21T07:43:53.169108&quot;       },       {         &quot;id&quot;: &quot;00000000-0000-0000-0000-000000000002&quot;,         &quot;hubId&quot;: &quot;00000000-0000-0000-0000-000000000010&quot;,         &quot;managerId&quot;: 5,         &quot;name&quot;: &quot;야채소매상&quot;,         &quot;contact&quot;: &quot;010-0000-0000&quot;,         &quot;address&quot;: &quot;야채소매상 주소지&quot;,         &quot;type&quot;: &quot;RECEIVER&quot;,         &quot;createdAt&quot;: &quot;2025-03-21T07:43:53.169108&quot;,         &quot;updatedAt&quot;: &quot;2025-03-21T07:43:53.169108&quot;       }     ],     &quot;totalElements&quot;: 2,     &quot;totalPages&quot;: 1,     &quot;pageNumber&quot;: 1,     &quot;pageSize&quot;: 10   } }</td>
    <td>마스터 관리자, 배송 담당자, 비회원, 업체 담당자, 허브 관리자</td>
    <td>No</td>
    </tr>
    <tr>
    <td>업체</td>
    <td>GET: /api/companies/{companyId}</td>
    <td></td>
    <td>{   &quot;message&quot;: &quot;업체 조회가 성공적으로 수행되었습니다.&quot;,   &quot;code&quot;: 200,   &quot;data&quot;: {     &quot;companyId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,     &quot;hubId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,     &quot;companyManagerId&quot;: 6,     &quot;name&quot;: &quot;야채도매상&quot;,     &quot;contact&quot;: &quot;010-0000-0000&quot;,     &quot;address&quot;: &quot;야채도매상 주소지&quot;,     &quot;type&quot;: &quot;SUPPLIER&quot;,     &quot;createdAt&quot;: &quot;2025-03-21T07:43:53.169108&quot;,     &quot;updatedAt&quot;: &quot;2025-03-21T07:43:53.169108&quot;   } }</td>
    <td>비회원</td>
    <td>No</td>
    </tr>
    <tr>
    <td>업체</td>
    <td>POST: /api/companies</td>
    <td>{   &quot;hubId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,   &quot;companyManagerId&quot;: 1,   &quot;name&quot; : &quot;생선도매상&quot;,   &quot;contact&quot;: &quot;010-0000-0000&quot;,   &quot;address&quot;: &quot;서울시 영등포구 어딘가&quot;,   &quot;type&quot;: &quot;RECEIVER&quot; }</td>
    <td>{   &quot;message&quot;: &quot;업체 생성이 성공적으로 수행되었습니다.&quot;,   &quot;code&quot;: 200,   &quot;data&quot;: null }</td>
    <td>마스터 관리자, 업체 담당자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>업체</td>
    <td>PATCH: /api/companies/{companyId}</td>
    <td>{   &quot;companyId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,   &quot;hubId&quot;: &quot;00000000-0000-0000-0000-000000000002&quot;,   &quot;name&quot; : &quot;해산물도매상&quot;,   &quot;contact&quot;: &quot;010-0000-0000&quot;,   &quot;address&quot;: &quot;서울시 영등포구 어딘가&quot; }</td>
    <td>{   &quot;message&quot;: &quot;업체 수정이 성공적으로 수행되었습니다.&quot;,   &quot;code&quot;: 200,   &quot;data&quot;: {     &quot;companyId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;   } }</td>
    <td>마스터 관리자, 업체 담당자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>업체</td>
    <td>DELETE: /api/companies/{companyId}</td>
    <td></td>
    <td>{   &quot;message&quot;: &quot;업체 삭제가 성공적으로 수행되었습니다.&quot;,   &quot;code&quot;: 200,   &quot;data&quot;: null }</td>
    <td>마스터 관리자, 업체 담당자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>업체</td>
    <td>GET: /internal/companies/{companyId}</td>
    <td></td>
    <td>{   &quot;message&quot;: &quot;업체 정보가 성공적으로 조회되었습니다.&quot;,   &quot;code&quot;: 200,   &quot;data&quot;: {     &quot;companyId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,     &quot;hubId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,     &quot;companyManagerUserId&quot;: 6,     &quot;name&quot;: &quot;야채도매상&quot;,     &quot;contact&quot;: &quot;010-0000-0000&quot;,     &quot;address&quot;: &quot;야채도매상 주소지&quot;,     &quot;type&quot;: &quot;SUPPLIER&quot;,     &quot;companyMangerSlackId&quot;: &quot;company2@slack.com&quot;,     &quot;companyManagerName&quot;: &quot;업체담당자&quot;,     &quot;createdAt&quot;: &quot;2025-03-21T20:32:15.226185&quot;,     &quot;updatedAt&quot;: &quot;2025-03-21T20:33:14.723778&quot;   } }</td>
    <td>마스터 관리자, 배송 담당자, 업체 담당자, 허브 관리자</td>
    <td>No</td>
    </tr>
    <tr>
    <td>업체</td>
    <td>GET: /internal/companies/managers/{companyManagerId}</td>
    <td></td>
    <td>{   &quot;message&quot;: &quot;업체 정보가 성공적으로 조회되었습니다.&quot;,   &quot;code&quot;: 200,   &quot;data&quot;: {     &quot;companyId&quot;: &quot;00000000-0000-0000-0000-000000000002&quot;,     &quot;hubId&quot;: &quot;00000000-0000-0000-0000-000000000010&quot;,     &quot;companyManagerUserId&quot;: 5,     &quot;name&quot;: &quot;야채소매상&quot;,     &quot;contact&quot;: &quot;010-0000-0000&quot;,     &quot;address&quot;: &quot;야채소매상 주소지&quot;,     &quot;type&quot;: &quot;RECEIVER&quot;,     &quot;companyMangerSlackId&quot;: &quot;company@slack.com&quot;,     &quot;companyManagerName&quot;: &quot;업체담당자&quot;,     &quot;createdAt&quot;: &quot;2025-03-21T20:32:15.226185&quot;,     &quot;updatedAt&quot;: &quot;2025-03-21T20:34:12.288444&quot;   } }</td>
    <td>마스터 관리자, 배송 담당자, 업체 담당자, 허브 관리자</td>
    <td>No</td>
    </tr>
    <tr>
    <td>상품</td>
    <td>GET: /api/products</td>
    <td>?min-price=1000&amp;max-price=10000&amp;company-id=&amp;company-name=&amp;name=&amp;is-deleted=&amp;start-created-at=&amp;end-created-at=</td>
    <td>{   &quot;message&quot;: &quot;상품이 성공적으로 조회되었습니다.&quot;,   &quot;code&quot;: 200,   &quot;data&quot;: {     &quot;contents&quot;: [       {         &quot;id&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,         &quot;hubId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,         &quot;companyId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,         &quot;companyName&quot;: &quot;야채도매상&quot;,         &quot;name&quot;: &quot;대파 10단&quot;,         &quot;price&quot;: 10000.00,         &quot;quantity&quot;: 100,         &quot;description&quot;: &quot;맛있는 대파&quot;,         &quot;createdAt&quot;: &quot;2025-03-20T14:48:26.378957&quot;,         &quot;updatedAt&quot;: &quot;2025-03-20T14:48:26.378957&quot;       },       {         &quot;id&quot;: &quot;00000000-0000-0000-0000-000000000002&quot;,         &quot;hubId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,         &quot;companyId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,         &quot;companyName&quot;: &quot;야채도매상&quot;,         &quot;name&quot;: &quot;상추 10묶음&quot;,         &quot;price&quot;: 10000.00,         &quot;quantity&quot;: 100,         &quot;description&quot;: &quot;맛있는 상추&quot;,         &quot;createdAt&quot;: &quot;2025-03-20T14:48:26.378957&quot;,         &quot;updatedAt&quot;: &quot;2025-03-20T14:48:26.378957&quot;       },       {         &quot;id&quot;: &quot;00000000-0000-0000-0000-000000000003&quot;,         &quot;hubId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,         &quot;companyId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,         &quot;companyName&quot;: &quot;야채도매상&quot;,         &quot;name&quot;: &quot;배추 10포기&quot;,         &quot;price&quot;: 10000.00,         &quot;quantity&quot;: 100,         &quot;description&quot;: &quot;맛있는 배추&quot;,         &quot;createdAt&quot;: &quot;2025-03-20T14:48:26.378957&quot;,         &quot;updatedAt&quot;: &quot;2025-03-20T14:48:26.378957&quot;       },       {         &quot;id&quot;: &quot;00000000-0000-0000-0000-000000000004&quot;,         &quot;hubId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,         &quot;companyId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,         &quot;companyName&quot;: &quot;야채도매상&quot;,         &quot;name&quot;: &quot;미나리 10단&quot;,         &quot;price&quot;: 10000.00,         &quot;quantity&quot;: 100,         &quot;description&quot;: &quot;맛있는 미나리&quot;,         &quot;createdAt&quot;: &quot;2025-03-20T14:48:26.378957&quot;,         &quot;updatedAt&quot;: &quot;2025-03-20T14:48:26.378957&quot;       }     ],     &quot;totalElements&quot;: 4,     &quot;totalPages&quot;: 1,     &quot;pageNumber&quot;: 1,     &quot;pageSize&quot;: 10   } }</td>
    <td>마스터 관리자, 배송 담당자, 비회원, 업체 담당자, 허브 관리자</td>
    <td>No</td>
    </tr>
    <tr>
    <td>상품</td>
    <td>GET: /api/products/{productId}</td>
    <td></td>
    <td>{   &quot;message&quot;: &quot;상품이 성공적으로 조회되었습니다.&quot;,   &quot;code&quot;: 200,   &quot;data&quot;: {     &quot;id&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,     &quot;hubId&quot;: &quot;00000000-0000-0000-0000-000000000002&quot;,     &quot;companyId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,     &quot;companyName&quot;: &quot;야채도매상&quot;,     &quot;name&quot;: &quot;대파 10단&quot;,     &quot;price&quot;: 10000.00,     &quot;quantity&quot;: 100,     &quot;description&quot;: &quot;맛있는 대파&quot;,     &quot;createdAt&quot;: &quot;2025-03-21T20:32:09.880394&quot;,     &quot;updatedAt&quot;: &quot;2025-03-21T20:39:28.200032&quot;   } }</td>
    <td>마스터 관리자, 배송 담당자, 비회원, 업체 담당자, 허브 관리자</td>
    <td>No</td>
    </tr>
    <tr>
    <td>상품</td>
    <td>POST: /api/products</td>
    <td>{   &quot;hubId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,   &quot;companyId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,   &quot;companyName&quot;: &quot;대파도매상&quot;,   &quot;name&quot; : &quot;양파 20묶음&quot;,   &quot;price&quot;: 10000,   &quot;quantity&quot;: 10000,   &quot;description&quot;: &quot;양파도 팝니다.&quot; }</td>
    <td>{   &quot;message&quot;: &quot;상품이 성공적으로 등록되었습니다.&quot;,   &quot;code&quot;: 200,   &quot;data&quot;: null }</td>
    <td>마스터 관리자, 업체 담당자</td>
    <td>No</td>
    </tr>
    <tr>
    <td>상품</td>
    <td>PATCH: /api/products/{productId}</td>
    <td>{   &quot;name&quot; : &quot;쪽파 20단&quot;,   &quot;price&quot;: 10000,   &quot;quantity&quot;: 1000,   &quot;description&quot;: &quot;대파에서 쪽파로 변경합니다.&quot; }</td>
    <td>{   &quot;message&quot;: &quot;상품이 성공적으로 수정되었습니다.&quot;,   &quot;code&quot;: 200,   &quot;data&quot;: {     &quot;id&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,     &quot;hubId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,     &quot;companyId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,     &quot;companyName&quot;: &quot;대파도매상&quot;,     &quot;name&quot;: &quot;쪽파 20단&quot;,     &quot;price&quot;: 10000,     &quot;quantity&quot;: 1000,     &quot;description&quot;: &quot;대파에서 쪽파로 변경합니다.&quot;,     &quot;createdAt&quot;: &quot;2025-03-17T22:01:07.300747&quot;   } }</td>
    <td>마스터 관리자, 업체 담당자, 허브 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>상품</td>
    <td>DELETE: /api/products/{productId}</td>
    <td></td>
    <td>{ &quot;message&quot;: &quot;상품이 성공적으로 삭제되었습니다.&quot;, &quot;code&quot;: 200, &quot;data&quot;: null }</td>
    <td>마스터 관리자, 업체 담당자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>상품</td>
    <td>GET: /internal/products?ids=…</td>
    <td></td>
    <td>{   &quot;message&quot;: &quot;상품 목록이 성공적으로 조회되었습니다.&quot;,   &quot;code&quot;: 200,   &quot;data&quot;: {     &quot;products&quot;: {       &quot;00000000-0000-0000-0000-000000000001&quot;: {         &quot;id&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,         &quot;hubId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,         &quot;companyId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,         &quot;companyName&quot;: &quot;대파도매상&quot;,         &quot;name&quot;: &quot;대파 10단&quot;,         &quot;price&quot;: 10000.00,         &quot;quantity&quot;: 100,         &quot;description&quot;: &quot;맛있는 대파&quot;       }     }   } }</td>
    <td>마스터 관리자, 업체 담당자</td>
    <td>No</td>
    </tr>
    <tr>
    <td>상품</td>
    <td>PATCH: /internal/products/stocks</td>
    <td></td>
    <td>{   &quot;message&quot;: &quot;상품 재고가 성공적으로 수정되었습니다.&quot;,   &quot;code&quot;: 200,   &quot;data&quot;: {     &quot;updateProductStockResponses&quot;: [       {         &quot;id&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,         &quot;status&quot;: &quot;SUCCESS&quot;       }     ]   } }</td>
    <td>마스터 관리자, 업체 담당자</td>
    <td>No</td>
    </tr>
    <tr>
    <td>상품</td>
    <td>PATCH: /internal/products/hub</td>
    <td>{   &quot;companyId&quot; : &quot;00000000-0000-0000-0000-000000000001&quot;,   &quot;hubId&quot;: &quot;00000000-0000-0000-0000-000000000002&quot; }</td>
    <td>{   &quot;message&quot;: &quot;상품 허브가 성공적으로 수정되었습니다.&quot;,   &quot;code&quot;: 200,   &quot;data&quot;: {     &quot;companyId&quot;: &quot;00000000-0000-0000-0000-000000000001&quot;,     &quot;hubId&quot;: &quot;00000000-0000-0000-0000-000000000002&quot;   } }</td>
    <td>마스터 관리자, 업체 담당자</td>
    <td>No</td>
    </tr>
    <tr>
    <td>상품</td>
    <td>DELETE: /internal/products</td>
    <td>?company-id=00000000-0000-0000-0000-000000000001</td>
    <td>{ &quot;message&quot;: &quot;해당 업체의 상품 목록이 성공적으로 삭제되었습니다.&quot;, &quot;code&quot;: 200, &quot;data&quot;: null }</td>
    <td>마스터 관리자, 업체 담당자</td>
    <td>No</td>
    </tr>
    <tr>
    <td>회원</td>
    <td>POST: /api/auth/signup</td>
    <td>{   &quot;username&quot;: &quot;sparta28&quot;,   &quot;password&quot;: &quot;qwerasd123!&quot;,   &quot;name&quot;:&quot;스파르타&quot;,   &quot;slackId&quot;:&quot;sparta28@spatra.com&quot;, }</td>
    <td>{     &quot;message&quot; : &quot;회원가입에 성공했습니다.&quot;       &quot;code&quot; : 201,     &quot;data&quot; : {         &quot;username&quot;:&quot;sprata28&quot;,         &quot;name&quot;:&quot;스파르타&quot;,         &quot;slackId&quot;:&quot;sparta28@spatra.com&quot;         } }</td>
    <td>비회원</td>
    <td>No</td>
    </tr>
    <tr>
    <td>회원</td>
    <td>POST: /api/auth/signin</td>
    <td>{   &quot;username&quot;: &quot;sparta28&quot;,   &quot;password&quot;: &quot;qwerasd123!&quot; }</td>
    <td>{     &quot;message&quot; : &quot;로그인에 성공했습니다.&quot;     &quot;code&quot; : 200     &quot;data&quot; : {         &quot;refreshToken&quot;: &quot;eyJhbGciOiJIUzI1NiJ9...&quot;     } }</td>
    <td>비회원</td>
    <td>No</td>
    </tr>
    <tr>
    <td>회원</td>
    <td>POST: /api/auth/logout</td>
    <td>{     &quot;userId&quot;:1 }</td>
    <td>{     &quot;message&quot; : &quot;로그아웃에 성공했습니다.&quot;       &quot;code&quot; : 200,     &quot;data&quot; : {         null     } }</td>
    <td>마스터 관리자, 배송 담당자, 업체 담당자, 허브 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>회원</td>
    <td>POST: /api/auth/refresh</td>
    <td>{     &quot;refreshToken&quot;: &quot;eyJhbGciOiJIUzI1NiJ9...&quot; }</td>
    <td>{     &quot;message&quot; : &quot;액세스 토큰이 재발급되었습니다.&quot;      &quot;code&quot; : 200,     &quot;data&quot; : {             &quot;refreshToken&quot;: &quot;eyJhbGciOiJIUzI1NiJ9...&quot;     } }</td>
    <td>마스터 관리자, 배송 담당자, 업체 담당자, 허브 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>회원</td>
    <td>PATCH: /api/users/{userId}/password</td>
    <td>{     &quot;currentPassword&quot;: &quot;oldPassword123&quot;,     &quot;newPassword&quot;: &quot;newSecurePassword456&quot; }</td>
    <td>{     &quot;message&quot; : &quot;비밀번호가 성공적으로 변경되었습니다.&quot;       &quot;code&quot; : 200     &quot;data&quot; : {         null     } }</td>
    <td>마스터 관리자, 배송 담당자, 업체 담당자, 허브 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>회원</td>
    <td>PATCH: /api/users/{userId}/slack-id</td>
    <td>{   &quot;newSlackId&quot;: &quot;sparta28@sparta.com&quot; }</td>
    <td>{     &quot;message&quot;: &quot;회원 Slack 아이디가 성공적으로 변경되었습니다.&quot;,     &quot;code&quot;: 200,     &quot;data&quot;: {         null     } }</td>
    <td>마스터 관리자, 배송 담당자, 업체 담당자, 허브 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>회원</td>
    <td>PATCH: /interal/users/{userId}/role</td>
    <td>{   &quot;role&quot;: &quot;ROLE_ADMIN&quot; }</td>
    <td>{     &quot;message&quot;: &quot;회원 권한이 성공적으로 변경되었습니다.&quot;,     &quot;code&quot;: 200,     &quot;data&quot;: {         null     } }</td>
    <td>마스터 관리자</td>
    <td>No</td>
    </tr>
    <tr>
    <td>회원</td>
    <td>GET: /interal/users/{userId}</td>
    <td></td>
    <td>{ &quot;userId&quot;: 1001, &quot;username&quot;: &quot;john_doe&quot;, &quot;slackId&quot;: &quot;U123456789&quot;, &quot;name&quot;: &quot;John Doe&quot;, &quot;role&quot;: &quot;ROLE_MASTER&quot;, &quot;createdAt&quot;: &quot;2025-03-20T14:30:00&quot;, &quot;deletedAt&quot;: null, &quot;deletedBy&quot;: null }</td>
    <td>마스터 관리자, 배송 담당자, 업체 담당자, 허브 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>회원</td>
    <td>GET: /interal/users/{userId}/slack-id</td>
    <td></td>
    <td>{     &quot;message&quot;: &quot;회원 Slack 아이디 조회 성공했습니다.&quot;,     &quot;code&quot;: 200,     &quot;data&quot;: {         &quot;slackId&quot;:&quot;sparta28@example.com&quot;     } }</td>
    <td>마스터 관리자, 배송 담당자, 업체 담당자, 허브 관리자</td>
    <td>No</td>
    </tr>
    <tr>
    <td>회원</td>
    <td>GET: /api/users</td>
    <td></td>
    <td>{     &quot;message&quot;: &quot;회원 정보 조회 성공&quot;,     &quot;code&quot;: 200,     &quot;data&quot;: [         {             &quot;userId&quot;: 1,             &quot;username&quot;: &quot;sparta28&quot;,             &quot;slackId&quot;: &quot;sparta28@example.com&quot;,             &quot;name&quot;: &quot;스파르타&quot;,             &quot;role&quot;: &quot;MASTER&quot;,             &quot;createdBy&quot;: 2,             &quot;createdAt&quot;: &quot;2025-03-12T12:00:00Z&quot;,             &quot;updatedBy&quot;: 2,             &quot;updatedAt&quot;: &quot;2025-03-12T12:30:00Z&quot;,             &quot;deletedBy&quot;: null,             &quot;deletedAt&quot;: null          },         {             &quot;userId&quot;: 2,             &quot;username&quot;: &quot;sparta29&quot;,             &quot;slackId&quot;: &quot;warrior99@example.com&quot;,             &quot;name&quot;: &quot;워리어&quot;,             &quot;role&quot;: &quot;ADMIN&quot;,             &quot;createdBy&quot;: 1,             &quot;createdAt&quot;: &quot;2025-02-25T08:15:00Z&quot;,             &quot;updatedBy&quot;: 3,             &quot;updatedAt&quot;: &quot;2025-03-10T15:45:00Z&quot;,             &quot;deletedBy&quot;: null,             &quot;deletedAt&quot;: null,         },         {             &quot;userId&quot;: 3,             &quot;username&quot;: &quot;sparta30&quot;,             &quot;slackId&quot;: &quot;guardian77@example.com&quot;,             &quot;name&quot;: &quot;가디언&quot;,             &quot;role&quot;: &quot;USER&quot;,             &quot;createdBy&quot;: 1,             &quot;createdAt&quot;: &quot;2024-12-05T14:20:00Z&quot;,             &quot;updatedBy&quot;: 2,             &quot;updatedAt&quot;: &quot;2025-02-20T10:05:00Z&quot;,             &quot;deletedBy&quot;: 5,             &quot;deletedAt&quot;: &quot;2025-03-01T09:30:00Z&quot;,          }     ],     &quot;pagination&quot;: {         &quot;currentPage&quot;: 0,         &quot;pageSize&quot;: 10,         &quot;totalPages&quot;: 5,         &quot;totalElements&quot;: 45     } }</td>
    <td>마스터 관리자, 허브 관리자</td>
    <td>No</td>
    </tr>
    <tr>
    <td>회원</td>
    <td>DELETE: /api/users/{userId}</td>
    <td>{   “deleterId”:1,   “deletedAt”: “2025-02-25T08:15:00”</td>
    <td>{     &quot;message&quot;: &quot;회원 삭제 성공&quot;,     &quot;code&quot;: 200,     &quot;data&quot;: {         &quot;userId&quot;: 1     } }</td>
    <td>마스터 관리자, 배송 담당자, 업체 담당자, 허브 관리자</td>
    <td>No</td>
    </tr>
    <tr>
    <td>메세지</td>
    <td>POST: /interal/messages</td>
    <td>{ &quot;orderId&quot;: &quot;a12b34c5-d67e-89f0-1234-56789abcdef0&quot;, &quot;orderUserName&quot;: &quot;John Doe&quot;, &quot;orderUserSlackId&quot;: &quot;U12345ABCD&quot;, &quot;messageSendAt&quot;: &quot;2025-03-20T10:30:00&quot;, &quot;requestDetails&quot;: &quot;배송 전에 연락 부탁드립니다.&quot;,  &quot;productName&quot;: &quot;Premium Coffee Beans&quot;, &quot;productQuantity&quot;: 3,  &quot;hubSource&quot;: &quot;Seoul Hub&quot;, &quot;hubWaypoint&quot;: &quot;Busan Hub&quot;, &quot;hubDestination&quot;: &quot;Jeju Hub&quot;,  &quot;deliveryManager&quot;: &quot;Alice Kim&quot;, &quot;deliveryManagerSlackId&quot;: &quot;U54321ZYXW&quot; }</td>
    <td>{     &quot;message&quot;: &quot;메시지가 성공적으로 전송되었습니다.&quot;,     &quot;code&quot;: 201,     &quot;data&quot;: {         &quot;id&quot;: &quot;550e8400-e29b-41d4-a716-446655440000&quot;,         &quot;targetSlackId&quot;: &quot;sparta28@sparta.com&quot;,         &quot;content&quot;: &quot;배송이 완료되었습니다.&quot;,         &quot;type&quot;: &quot;MASTER&quot;,         &quot;sendTime&quot;: &quot;2025-03-13T12:30:00Z&quot;,         &quot;createdBy&quot;: 1,         &quot;createdAt&quot;: &quot;2025-03-13T12:31:00Z&quot;     } }</td>
    <td>마스터 관리자, 배송 담당자, 업체 담당자, 허브 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>메세지</td>
    <td>GET: /internal/messages</td>
    <td></td>
    <td>{    &quot;message&quot;: &quot;메시지 목록 조회 성공&quot;,     &quot;code&quot;: 200,     &quot;data&quot;: {         &quot;content&quot;: [             {                 &quot;id&quot;: &quot;550e8400-e29b-41d4-a716-446655440000&quot;,                 &quot;targetSlackId&quot;: &quot;sparta28@sparta.com&quot;,                 &quot;contents&quot;: &quot;배송이 완료되었습니다.&quot;,                 &quot;type&quot;: &quot;MASTER&quot;,                 &quot;sendAt&quot;: &quot;2025-03-13T12:30:00Z&quot;,                 &quot;createdBy&quot;: 1,                 &quot;createdAt&quot;: &quot;2025-03-13T12:31:00Z&quot;,                 &quot;modifiedBy&quot;: null,                 &quot;modifiedAt&quot;: null,                 &quot;deletedBy&quot;: null,                 &quot;deletedAt&quot;: null             },             {                 &quot;id&quot;: &quot;670e8400-e29b-41d4-a716-446655440001&quot;,                 &quot;targetSlackId&quot;: &quot;john.doe@slack.com&quot;,                 &quot;contents&quot;: &quot;상품이 입고되었습니다.&quot;,                 &quot;type&quot;: &quot;HUB_MANAGER&quot;,                 &quot;sendAt&quot;: &quot;2025-03-13T14:00:00Z&quot;,                 &quot;createdBy&quot;: 2,                 &quot;createdAt&quot;: &quot;2025-03-13T14:01:00Z&quot;,                 &quot;modifiedBy&quot;: null,                 &quot;modifiedAt&quot;: null,                 &quot;deletedBy&quot;: null,                 &quot;deletedAt&quot;: null             }         ],     &quot;pagination&quot;: {         &quot;currentPage&quot;: 0,         &quot;pageSize&quot;: 10,         &quot;totalPages&quot;: 5,         &quot;totalElements&quot;: 45     }   } }</td>
    <td>마스터 관리자, 배송 담당자, 업체 담당자, 허브 관리자</td>
    <td>No</td>
    </tr>
    <tr>
    <td>주문</td>
    <td>GET: /api/orders</td>
    <td>?page=1&amp;size=10&amp;sort=createdAt,desc&amp;min-total-price=1000&amp;max-total-price=10000&amp;supplier-company-name=공급업체명&amp;receiving-company-name=수령업체명&amp;name=밀가루&amp;address=서울특별시 동작구&amp;contact=010-0000-0000&amp;status=COMPLETED&amp;start-created-at=2023-03-10T20:40:00&amp;end-created-at=2023-03-11T23:40:00?is-deleted=false</td>
    <td>{   &quot;message&quot; : &quot;주문 조회가 성공적으로 처리되었습니다.&quot;,               &quot;code&quot; : 123,               &quot;data&quot; : {     &quot;totalElements&quot; : 100,               &quot;pageSize&quot; : 10,               &quot;pageNumber&quot; : 1,               &quot;totalPages&quot; : 10,           &quot;orders&quot; :    [{                   &quot;orderId&quot; : &quot;00000000-0000-0000-0000-000000000001&quot;,               &quot;supplierCompanyId&quot; : &quot;00000000-0000-0000-0000-000000000001&quot;,           &quot;supplierCompanyName&quot; : &quot;공급 업체명&quot;,           &quot;receivingCompanyId&quot; : &quot;00000000-0000-0000-0000-000000000001&quot;,           &quot;receivingCompanyName&quot; : &quot;수령 업체명&quot;,               &quot;deliveryId&quot; : &quot;00000000-0000-0000-0000-000000000001&quot;,           &quot;name&quot; : &quot;밀가루 5kg 외 6건&quot;,               &quot;totalPrice&quot; : 100000,               &quot;createdAt&quot; : &quot;2023-03-10T20:50:00&quot;,               &quot;modifiedAt&quot; : &quot;2023-03-10T20:50:00&quot;     }]   } }</td>
    <td>마스터 관리자, 업체 담당자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>주문</td>
    <td>GET: /api/orders/{orderId}</td>
    <td></td>
    <td>{    &quot;message&quot;:&quot;주문이 성공적으로 조회되었습니다.&quot;,    &quot;code&quot;:200,    &quot;data&quot;:{       &quot;id&quot;:&quot;00000000-0000-0000-0000-000000000001&quot;,       &quot;supplierCompanyId&quot;:&quot;00000000-0000-0000-0000-000000000001&quot;,       &quot;receivingCompanyId&quot;:&quot;00000000-0000-0000-0000-000000000001&quot;,       &quot;deliveryId&quot;:null,       &quot;supplierCompanyName&quot;:&quot;공급업체명&quot;,       &quot;name&quot;:&quot;밀가루 5kg 외 4건&quot;,       &quot;totalPrice&quot;:10000.00,       &quot;request&quot;:&quot;17일 오전 10시까지 배송 부탁드립니다.&quot;,       &quot;status&quot;:&quot;ACCEPTED&quot;,       &quot;createdAt&quot;:&quot;2025-03-15T03:53:40.184447&quot;,       &quot;ordererInfo&quot;:{          &quot;id&quot;:&quot;00000000-0000-0000-0000-000000000001&quot;,          &quot;receivingCompanyName&quot;:&quot;수령업체명&quot;,          &quot;receivingCompanyAddress&quot;:&quot;서울시 영등포구 영등포길 14&quot;,          &quot;receivingCompanyContact&quot;:&quot;010-0000-0000&quot;       },       &quot;orderItems&quot;:[          {             &quot;id&quot;:&quot;00000000-0000-0000-0000-000000000001&quot;,             &quot;productId&quot;:&quot;00000000-0000-0000-0000-000000000001&quot;,             &quot;name&quot;:&quot;밀가루 5kg&quot;,             &quot;quantity&quot;:10,             &quot;price&quot;:1000.00          }       ]    } }</td>
    <td>마스터 관리자, 업체 담당자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>주문</td>
    <td>POST: /api/orders</td>
    <td>{   &quot;supplierCompanyId&quot; : &quot;00000000-0000-0000-0000-000000000001&quot;,         &quot;receivingCompanyId&quot; : &quot;00000000-0000-0000-0000-000000000001&quot;,         &quot;supplierCompanyName&quot; : &quot;공급업체명&quot;,         &quot;receivingCompanyName&quot; : “수령업체명&quot;,         &quot;receivingCompanyAddress&quot; : &quot;수령 업체 주소&quot;,         &quot;receivingCompanyContact&quot; : “010-0000-0000&quot;,         &quot;request&quot; : &quot;10일 오전 10시까지 배송해주세요.&quot;,         &quot;orderItems&quot; :    [{         &quot;productId&quot; : &quot;00000000-0000-0000-0000-000000000001&quot;,         &quot;name&quot; : &quot;밀가루 5kg&quot;,         &quot;quantity&quot; : 1,         &quot;price&quot;: 10000         }, {                  }     ] }</td>
    <td>{     &quot;message&quot; : &quot;주문 생성이 성공적으로 수행되었습니다.&quot;,     &quot;code&quot; : 123 }</td>
    <td>마스터 관리자, 업체 담당자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>주문</td>
    <td>PATCH: /api/orders/{orderId}/cancel</td>
    <td></td>
    <td>{   &quot;message&quot; : &quot;주문 취소가 성공적으로 처리되었습니다.&quot;,               &quot;code&quot; : 123,   &quot;data&quot; : {       &quot;orderId&quot; : &quot;00000000-0000-0000-0000-000000000001&quot;,       &quot;status&quot; : &quot;CANCELED&quot;   }             }</td>
    <td>마스터 관리자, 업체 담당자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>주문</td>
    <td>DELETE: /api/orders/{orderId}</td>
    <td></td>
    <td>{   &quot;message&quot; : &quot;주문 삭제가 성공적으로 처리되었습니다.&quot;,               &quot;code&quot; : 123 }</td>
    <td>마스터 관리자, 업체 담당자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>주문</td>
    <td>GET: /internal/orders/{orderId}</td>
    <td></td>
    <td>{    &quot;message&quot;:&quot;주문이 성공적으로 조회되었습니다.&quot;,    &quot;code&quot;:200,    &quot;data&quot;:{       &quot;id&quot;:&quot;00000000-0000-0000-0000-000000000001&quot;,       &quot;supplierCompanyId&quot;:&quot;00000000-0000-0000-0000-000000000001&quot;,       &quot;receivingCompanyId&quot;:&quot;00000000-0000-0000-0000-000000000001&quot;,       &quot;deliveryId&quot;:null,       &quot;supplierCompanyName&quot;:&quot;공급업체명&quot;,       &quot;name&quot;:&quot;밀가루 5kg 외 4건&quot;,       &quot;totalPrice&quot;:10000.00,       &quot;request&quot;:&quot;17일 오전 10시까지 배송 부탁드립니다.&quot;,       &quot;status&quot;:&quot;ACCEPTED&quot;,       &quot;createdAt&quot;:&quot;2025-03-15T03:53:40.184447&quot;,       &quot;ordererInfo&quot;:{          &quot;id&quot;:&quot;00000000-0000-0000-0000-000000000001&quot;,          &quot;receivingCompanyName&quot;:&quot;수령업체명&quot;,          &quot;receivingCompanyAddress&quot;:&quot;서울시 영등포구 영등포길 14&quot;,          &quot;receivingCompanyContact&quot;:&quot;010-0000-0000&quot;       },       &quot;orderItems&quot;:[          {             &quot;id&quot;:&quot;00000000-0000-0000-0000-000000000001&quot;,             &quot;productId&quot;:&quot;00000000-0000-0000-0000-000000000001&quot;,             &quot;name&quot;:&quot;밀가루 5kg&quot;,             &quot;quantity&quot;:10,             &quot;price&quot;:1000.00          }       ]    } }</td>
    <td>마스터 관리자, 배송 담당자, 업체 담당자, 허브 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>주문</td>
    <td>PATCH: /internal/orders/{orderId}/confirm</td>
    <td></td>
    <td>{   &quot;message&quot; : &quot;주문 확정이 성공적으로 처리되었습니다.&quot;,               &quot;code&quot; : 123,   &quot;data&quot; : {       &quot;orderId&quot; : &quot;00000000-0000-0000-0000-000000000001&quot;,       &quot;status&quot; : &quot;CONFIRMED&quot;   }             }</td>
    <td>마스터 관리자, 업체 담당자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>주문</td>
    <td>PATCH: /internal/orders/{orderId}/status</td>
    <td>{     &quot;status&quot;: “DISPATCHED&quot; }</td>
    <td>{   &quot;message&quot; : &quot;주문 상태 변경이 성공적으로 처리되었습니다.&quot;,               &quot;code&quot; : 123,   &quot;data&quot; : {       &quot;orderId&quot; : &quot;00000000-0000-0000-0000-000000000001&quot;,       &quot;status&quot; : &quot;DISPATCHED&quot;   }             }</td>
    <td>마스터 관리자, 배송 담당자, 업체 담당자, 허브 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>주문</td>
    <td>PATCH: /internal/orders/{orderId}/cancel - 보류</td>
    <td></td>
    <td>{   &quot;message&quot; : &quot;주문 취소가 성공적으로 처리되었습니다.&quot;,               &quot;code&quot; : 123,   &quot;data&quot; : {       &quot;orderId&quot; : &quot;00000000-0000-0000-0000-000000000001&quot;,       &quot;status&quot; : &quot;CANCELED&quot;   }             }</td>
    <td>마스터 관리자, 업체 담당자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>배송</td>
    <td>POST: /api/deliveries</td>
    <td>{     &quot;orderId&quot; : &quot;주문 ID&quot;,     &quot;sourceHubId&quot; : &quot;출발지 허브 ID&quot;,     &quot;destinationHubId&quot; : &quot;도착지 허브 ID&quot;,     &quot;receiveCompanyId&quot; : &quot;수령 업체 ID&quot; }</td>
    <td>{     &quot;message&quot; : &quot;&quot; // 응답 메세지      &quot;code&quot; : 123 // 응답 코드      &quot;data&quot; : {         &quot;deliveryId&quot; : &quot;생성된 배달 ID&quot;     } }</td>
    <td>마스터 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>배송</td>
    <td>GET: /api/deliveries</td>
    <td>?page=1&amp;size=30&amp;sort=createdAt,asc&amp;search=SHIPPED</td>
    <td>{     &quot;message&quot; : &quot;&quot; // 응답 메세지      &quot;code&quot; : 123 // 응답 코드      &quot;data&quot; : {         &quot;totalElements&quot; : 123, // 전체 컨텐츠 수          &quot;pageSize&quot; : 123, // 현재 페이지 노출 수          &quot;pageNumber&quot; : 123, // 현재 페이지          &quot;totalPages&quot; : 123 // 전체 페이지          &quot;contents&quot; : [             {                 &quot;deliveryId&quot; : &quot;배송 Id&quot;,                 &quot;status&quot; : &quot;배송 상태&quot;,                 &quot;createdAt&quot; : &quot;배송 생성 일자&quot;,                 &quot;address&quot; : &quot;받는 업체 주소&quot;             },             {                 &quot;deliveryId&quot; : &quot;배송 Id&quot;,                 &quot;status&quot; : &quot;배송 상태&quot;,                 &quot;createdAt&quot; : &quot;배송 생성 일자&quot;,                 &quot;address&quot; : &quot;받는 업체 주소&quot;             }         ]     } }</td>
    <td>마스터 관리자, 배송 담당자, 업체 담당자, 허브 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>배송</td>
    <td>GET: /api/deliveries/{deliveryId}</td>
    <td></td>
    <td>{     &quot;message&quot; : &quot;&quot; // 응답 메세지      &quot;code&quot; : 123 // 응답 코드      &quot;data&quot; : {     &quot;deliveryId&quot;: &quot;배송 고유 식별 번호&quot;,     &quot;orderId&quot;: &quot;주문 ID&quot;,     &quot;companyDeliveryManagerName&quot;: &quot;업체 배송 담당자 이름&quot;,     &quot;status&quot;: &quot;배송 상태&quot;,     &quot;sourceHubName&quot;: &quot;출발지 허브 이름&quot;,     &quot;destinationHubName&quot;: &quot;목적지 허브 이름&quot;,     &quot;companyName&quot;: &quot;배송 받는 업체 이름&quot;,     &quot;address&quot;: &quot;배송 받는 업체 주소&quot;     &quot;createdAt&quot;: &quot;생성일자&quot;,     &quot;updatedAt&quot;: &quot;수정일자&quot;     &quot;deliveryRouteList&quot;  : [     {         &quot;id&quot;: &quot;PK&quot;,         &quot;deliveryId&quot;: &quot;배송 id&quot;,         &quot;deliveryManagerId&quot;: &quot;배송담당자 id&quot;,         &quot;sourceHubId&quot;: &quot;source 허브 id&quot;,         &quot;destinationHubId&quot;: &quot;destination 허브 id&quot;,         &quot;deliveryManagerName&quot;: &quot;배송담당자이름&quot;,         &quot;sequence&quot;: &quot;경로상순서&quot;,         &quot;expectedDistanceM&quot;: &quot;예상거리&quot;,         &quot;expectedTimeMin&quot;: &quot;예상소요시간&quot;,         &quot;realDistanceM&quot;: &quot;실제거리&quot;,         &quot;realTimeMin&quot;: &quot;실제소요시간&quot;,         &quot;type&quot;: &quot;배송유형&quot;,         &quot;createdBy&quot;: &quot;생성자&quot;,         &quot;createdAt&quot;: &quot;생성일자&quot;,         &quot;updatedBy&quot;: &quot;수정자&quot;,         &quot;updatedAt&quot;: &quot;수정일자&quot;,         &quot;status&quot;: &quot;상태&quot;        },        ...     ]     } }</td>
    <td>배송 담당자, 업체 담당자, 허브 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>배송</td>
    <td>PATCH: /api/deliveries/{deliveryId}</td>
    <td>{   &quot;companyDeliveryManagerId&quot;: &quot;업체 배송 담당자 ID&quot;,   &quot;status&quot;: &quot;배송 상태 &quot; }</td>
    <td>{     &quot;message&quot; : &quot;&quot; // 응답 메세지      &quot;code&quot; : 123 // 응답 코드      &quot;data&quot; : {         &quot;deliveryId&quot; : &quot;수정된 deliveryId&quot;     } }</td>
    <td>마스터 관리자, 배송 담당자, 허브 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>배송</td>
    <td>DELETE: /api/deliveries/{deliveryId}</td>
    <td></td>
    <td>{     &quot;message&quot; : &quot;&quot; // 응답 메세지      &quot;code&quot; : 123 // 응답 코드      &quot;data&quot; : {         &quot;deliveryId&quot; : &quot;삭제된 배송 ID&quot;     } }</td>
    <td>마스터 관리자, 허브 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>배송</td>
    <td>PATCH: /api/deliveries/{deliveryId}/route/{deliveryRouteId}</td>
    <td>{     &quot;realDistanceM&quot; : 실제 측정 거리 ,     &quot;realTimeMin&quot; : 실제 측정 시간 ,        &quot;status&quot; : &quot;변경할 status&quot;,      &quot;deliveryManagerId&quot; : &quot;새로운 deliveryManager Id&quot;,         &quot;deliveryManagerName : &quot;새로운 deliveryManager 이름&quot;      }</td>
    <td>{     &quot;message&quot; : &quot;&quot; // 응답 메세지      &quot;code&quot; : 123 // 응답 코드      &quot;data&quot; : {         &quot;deliveryId&quot; : &quot;상세조회를 위한 deliveryId&quot;     } }</td>
    <td>마스터 관리자, 배송 담당자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>배송</td>
    <td>POST: /internal/deliveries</td>
    <td>{     &quot;orderId&quot; : &quot;주문 ID&quot;,     &quot;startHubId&quot; : &quot;출발지 허브 ID&quot;,     &quot;endHubId&quot; : &quot;도착지 허브 ID&quot;,     &quot;receiveCompanyId&quot; : &quot;수령 업체 ID&quot; }</td>
    <td>{     &quot;message&quot; : &quot;&quot; // 응답 메세지      &quot;code&quot; : 123 // 응답 코드      &quot;data&quot; : {         &quot;deliveryId&quot; : &quot;생성된 배달 ID&quot;     } }</td>
    <td>업체 담당자</td>
    <td>No</td>
    </tr>
    <tr>
    <td>배송</td>
    <td>PATCH: /internal/deliveries/{deliveryId}</td>
    <td>{   &quot;companyDeliveryManagerId&quot;: &quot;업체 배송 담당자 ID&quot;,   &quot;status&quot;: &quot;배송 상태 &quot; }</td>
    <td>{     &quot;message&quot; : &quot;&quot; // 응답 메세지      &quot;code&quot; : 123 // 응답 코드      &quot;data&quot; : {         &quot;deliveryId&quot; : &quot;수정된 deliveryId&quot;     } }</td>
    <td>업체 담당자</td>
    <td>No</td>
    </tr>
    <tr>
    <td>배송담당자</td>
    <td>POST: /api/delivery-managers</td>
    <td>{     &quot;hubId&quot;: &quot;허브 고유 식별 번호&quot;,     &quot;type&quot;: &quot;배송담당자 유형&quot;,     &quot;userId&quot;: &quot;회원id&quot; }</td>
    <td>{     &quot;message&quot; : &quot;&quot; // 응답 메세지      &quot;code&quot; : 123 // 응답 코드      &quot;data&quot; : {         &quot;deliveryManagerId&quot; : &quot;생성된 배송담당자 ID&quot;     } }</td>
    <td>마스터 관리자, 허브 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>배송담당자</td>
    <td>GET: /api/delivery-managers</td>
    <td>?page=1&amp;size=30&amp;sort=createdAt,asc&amp;search=HUB_DELIVERY</td>
    <td>{     &quot;message&quot; : &quot;&quot; // 응답 메세지      &quot;code&quot; : 123 // 응답 코드      &quot;data&quot; : {         &quot;totalElements&quot; : 123, // 전체 컨텐츠 수          &quot;totalPages&quot; : 123, // 전체 페이지 수          &quot;pageSize&quot; : 123, // 현재 페이지 노출 수          &quot;pageNumber&quot; : 123 // 현재 페이지          &quot;contents&quot; : [         {             &quot;deliveryManagerId&quot;: &quot;배송담당자 고유 식별 번호&quot;,             &quot;hubId&quot;: &quot;허브 고유 식별 번호&quot;,             &quot;type&quot;: &quot;배송담당자 유형&quot;,             &quot;deliverySequenceNumber&quot;: &quot;배송순번번호&quot;,             &quot;createdAt&quot;: &quot;배송담당자 생성일자&quot;,             &quot;modifiedAt&quot;: &quot;배송담당자 수정일자&quot;,             &quot;createdBy&quot;: &quot;배송담당자 생성자&quot;,             “updatedAt&quot;: &quot;배송담당자 수정자&quot;,             &quot;userId&quot;: &quot;회원id&quot;         },         ...     ]     } }</td>
    <td>마스터 관리자, 배송 담당자, 허브 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>배송담당자</td>
    <td>GET: /api/delivery-managers/{deliveryManagersId}</td>
    <td></td>
    <td>{     &quot;message&quot; : &quot;&quot; // 응답 메세지      &quot;code&quot; : 123 // 응답 코드      &quot;data&quot; : {         &quot;deliveryManagerId&quot;: &quot;배송담당자 고유 식별 번호&quot;,         &quot;hubId&quot;: &quot;허브 고유 식별 번호&quot;,         &quot;type&quot;: &quot;배송담당자 유형&quot;,         &quot;deliverySequenceNumber&quot;: &quot;배송순번번호&quot;,         &quot;createdAt&quot;: &quot;배송담당자 생성일자&quot;,         &quot;modifiedAt&quot;: &quot;배송담당자 수정일자&quot;,         &quot;createdBy&quot;: &quot;배송담당자 생성자&quot;,         &quot;modifiedBy&quot;: &quot;배송담당자 수정자&quot;,         &quot;userId&quot;: &quot;회원id&quot;     } }</td>
    <td>마스터 관리자, 배송 담당자, 허브 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>배송담당자</td>
    <td>PATCH: /api/delivery-managers/{deliveryManagerId}</td>
    <td>{     &quot;type&quot; : &quot;수정할 타입&quot;,     &quot;deliverySequenceNumber&quot; : &quot;수정할 배송순번번호&quot; }</td>
    <td>{     &quot;message&quot; : &quot;&quot; // 응답 메세지      &quot;code&quot; : 123 // 응답 코드      &quot;data&quot; : {         &quot;deliveryManagerId&quot;: &quot;배송담당자 고유 식별 번호&quot;     } }</td>
    <td>마스터 관리자, 허브 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>배송담당자</td>
    <td>DELETE: /api/delivery-managers/{deliveryManagerId}</td>
    <td></td>
    <td>{     &quot;message&quot; : &quot;&quot; // 응답 메세지      &quot;code&quot; : 123 // 응답 코드      &quot;data&quot; : {         &quot;deliveryManagerId&quot;: &quot;배송담당자 고유 식별 번호&quot;     } }</td>
    <td>마스터 관리자, 허브 관리자</td>
    <td>Yes</td>
    </tr>
    <tr>
    <td>배송담당자</td>
    <td>GET: /internal/delivery-managers/{deliveryManagersId}</td>
    <td></td>
    <td>{     &quot;message&quot; : &quot;&quot; // 응답 메세지      &quot;code&quot; : 123 // 응답 코드      &quot;data&quot; : {         &quot;deliveryManagerId&quot;: &quot;배송담당자 고유 식별 번호&quot;,         &quot;hubId&quot;: &quot;허브 고유 식별 번호&quot;,         &quot;type&quot;: &quot;배송담당자 유형&quot;,         &quot;deliverySequenceNumber&quot;: &quot;배송순번번호&quot;,         &quot;createdAt&quot;: &quot;배송담당자 생성일자&quot;,         &quot;modifiedAt&quot;: &quot;배송담당자 수정일자&quot;,         &quot;createdBy&quot;: &quot;배송담당자 생성자&quot;,         &quot;modifiedBy&quot;: &quot;배송담당자 수정자&quot;,         &quot;userId&quot;: &quot;회원id&quot;     } }</td>
    <td>마스터 관리자, 허브 관리자</td>
    <td>No</td>
    </tr>
    </tbody>
    </table>
</div>