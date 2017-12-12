heroku logs --source app --tail --app=hotel-management-app
  

"start": "ng serve --proxy-config proxy.config.json",


http://localhost:3000/service/authenticate

http://localhost:3000/service/branch

http://localhost:3000/service/branch

 {
            
            "name": "Sanzonaaaa",
            "description": "tes test ",
            "address": "guramishvili 27",
            "org_id": 4
        }

http://localhost:3000/service/branch/104

http://localhost:3000/service/branch/84




http://localhost:3000/service/category/84
http://localhost:3000/service/category
{
            
            "name": "VI1",
            "description": "VIP1",
            "branch_id": 84
        }

http://localhost:3000/service/category/124
http://localhost:3000/service/service
{
           
            "name": "dfg",
            "description": "dfgfdg",
            "branch_id": 84
        }
http://localhost:3000/service/service/24
http://localhost:3000/service/service/54
{
           
            "name": "dfg",
            "description": "dfgfdg",
            "branch_id": 84
        }




http://localhost:3000/service/room/84
http://localhost:3000/service/room
{
            
            "room_no": "ds123sdsdc213",
            "name": "sd",
            "description": "sd",
            "branch_id": 84
        }
http://localhost:3000/service/room/24
http://localhost:3000/service/room/44
{
            
            "room_no": "2232sdfds",
            "name": "sdsdfdsfdsf",
            "description": "sdsfdsfd",
            "branch_id": 84
        }


http://localhost:3000/service/reservation

{
  "person": {
    "id": null,
    "personal_no": "dfg",
    "first_name": "dfg",
    "last_name": "fdg",
    "email": "dfg",
    "gender": "Male",
    "address": "dfg",
    "birthdate": "2017-08-09T20:00:00.000Z",
    "phone": "dfg"
  },
  "reservation": {
    "id": null,
    "personal_no": null,
    "create_date": null,
    "update_date": null,
    "status_id": null,
    "reservationDetail": [
      {
        "id": null,
        "reservation_id": null,
        "create_date": null,
        "update_date": null,
        "status_id": null,
        "room_id": 44,
        "start_date": "2017-08-09T18:04:26.938Z",
        "end_date": "2017-08-09T18:04:26.938Z",
        "category_id": 64,
        "reservationPerson": null,
        "reservationService": null
      },
      {
        "id": null,
        "reservation_id": null,
        "create_date": null,
        "update_date": null,
        "status_id": null,
        "room_id": 54,
        "start_date": "2017-08-09T18:05:53.244Z",
        "end_date": "2017-08-09T18:05:53.244Z",
        "category_id": 74,
        "reservationPerson": null,
        "reservationService": null
      }
    ]
  }
}







    $scope.getAll = function() {
      return CategoriesService.getSchedule({
        accountID: $rootScope.userData.account,
        branchID: $rootScope.currentBranch,
        scheduleFrom: $scope.dateRange[0].toFormattedString(),
        scheduleTo: $scope.dateRange[$scope.segment - 1].toFormattedString()
      }, function(data) {
        $scope.categories = data;

        function Schedule(id, status, startDate, endDate, cycleId, paymentType, firstName, personCode, dayDiff, currentDate, action, isAvailable, shedule, branch) {
          this.id = id;
          this.status = status;
          this.startDate = startDate;
          this.endDate = endDate;
          this.cycleId = cycleId;
          this.paymentType = paymentType;
          this.firstName = firstName;
          this.personCode = personCode;
          this.dayDiff = dayDiff;
          this.currentDate = currentDate;
          this.action = action;
          this.isAvailable = isAvailable;
          this.shedule = shedule;
          this.branch = branch;
        }
        for (var i = 0; i < $scope.categories.length; i++) { // Loop Through Categories
          if ($scope.categories[i].Rooms.length > 0) {
            for (var j = 0; j < $scope.categories[i].Rooms.length; j++) { // Loop Through Rooms from Category
              if ($scope.categories[i].Rooms[j].Schedule.length > 0) {
                var sheduleArray = [];
                var a = 0;
                var d = a;
                var sumDayFiff = 0;
                for (var t = 0; t < $scope.categories[i].Rooms[j].Schedule.length; t++) {
                  var sheduleFrom = new Date($scope.categories[i].Rooms[j].Schedule[t].startDate);
                  var sheduleTo = new Date($scope.categories[i].Rooms[j].Schedule[t].endDate);
                  var status = $scope.categories[i].Rooms[j].Schedule[t].status;
                  var oneDay = 24 * 60 * 60 * 1000;
                  var diffDays = Math.round(Math.abs((sheduleFrom.getTime() - sheduleTo.getTime()) / (oneDay)));
                  for (a; a < $scope.segment; a++) {
                    var current = new Date($scope.dateRange[d]);
                    if (current >= sheduleFrom && current <= sheduleTo) {
                      sheduleArray[a] = new Schedule($scope.categories[i].Rooms[j].Schedule[t].id, status, sheduleFrom, sheduleTo, $scope.categories[i].Rooms[j].Schedule[t].Cycle.id, $scope.categories[i].Rooms[j].Schedule[t].Cycle.paymentType, $scope.categories[i].Rooms[j].Schedule[t].Cycle.Client.firstName, $scope.categories[i].Rooms[j].Schedule[t].Cycle.Client.personCode, diffDays, current, "reservationModal('" + current + "')", false, $scope.categories[i].Rooms[j].Schedule[t], $scope.categories[i].Rooms[j].branch);
                      a++;
                      d = d + diffDays;
                      sumDayFiff = sumDayFiff + diffDays;
                      break;
                    } else {
                      sheduleArray[a] = new Schedule("", "free", "", "", "", "", "", "", "", current, "reservationModal('" + current + "')", true, null, null);
                    }
                    d++;
                  }
                  sumDayFiff--;
                }
                for (a; a < $scope.segment - sumDayFiff; a++) {
                  sheduleArray[a] = new Schedule("", "free", "", "", "", "", "", "", "", $scope.dateRange[d + 1], "reservationModal('" + $scope.dateRange[d] + "')", true, null, null);
                  d++;
                }
                $scope.categories[i].Rooms[j].Schedule = sheduleArray;
              } else {
                for (var f = 0; f < $scope.segment; f++) {
                  $scope.categories[i].Rooms[j].Schedule[f] = new Schedule("", "free", "", "", "", "", "", "", "", $scope.dateRange[f], "reservationModal('" + $scope.dateRange[f] + "')", true, null, null);
                }
              }
            }
          }
        }
      });


     <table class="table table-bordered table-striped table-condensed timeline-table">
          <thead>
            <tr>
              <th class="room-title">ოთახები</th>
              <th ng-repeat="dateSingle in dateRange">
                <div class="date-dt-bold">{{dateSingle | date:'d'}}</div>
                <div class="date-dt-lite">{{dateSingle | date:'MM'}}</div>
                <div class="date-dt-lite">{{dateSingle | date:'EEE' | limitTo : 2 : 0}}</div>
              </th>
            </tr>
          </thead>   
          
          <tbody ng-repeat="caterory in categories">
            <tr>
              <td colspan="61">{{ caterory.name }}</td> 
            </tr>
            <tr ng-repeat="room in caterory.Rooms">
              <td>{{room.roomNo}}</td>
              <td  colspan="{{schedule.dayDiff}}" ng-click="reservationModal(schedule.currentDate,categories,caterory.name,room.roomNo,schedule.isAvailable,schedule.shedule,schedule.branch)" ng-init="schedule.action=schedule.action" ng-repeat="schedule in room.Schedule" class={{schedule.status}}>{{schedule.firstName}}</td>
            </tr>
          </tbody>
        </table>  