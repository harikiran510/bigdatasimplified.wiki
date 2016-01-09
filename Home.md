lac_fu_hist_master = LOAD 'lac_fu_hist_master' USING org.apache.hive.hcatalog.pig.HCatLoader();

GroupedData = GROUP lac_fu_hist_master BY (lac_no);

AggregatedFields = FOREACH GroupedData {
area_code_unique = DISTINCT lac_fu_hist_master.area_code;
generate group as lac_no,COUNT(area_code_unique) as area_code_cnt;
}

CurrentData = FOREACH GroupedData {
orderedrecords = ORDER lac_fu_hist_master BY last_updt asc;
currentrecord = LIMIT orderedrecords 1;
generate FLATTEN(currentrecord);
}

--SampleData = FOREACH CurrentData GENERATE lac_fu_hist_master.lac_no;
FinalData = JOIN AggregatedFields by lac_no,CurrentData by lac_no;

FinalOutput = FOREACH FinalData generate CurrentData.currentrecord::lac_no as lac_no,AggregatedFields::area_code_cnt as area_code_cnt;

AggregatedData = LIMIT FinalOutput 3;

STORE AggregatedData into '/user/root/sampleoutpu30t';

