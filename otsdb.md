### Get metric

`http :4242/api/query start==1590428400.000 end==1590428401.000 m==avg:kilda.flow.rtt ms==1`
### Put metric

`http post :4242/api/put metric=kilda.flow.rtt timestamp=1590428400500 value=200 tags:='{"direction": "forward", "flowid": "flow1"}'`