# Project-1

--offences against the person in North Brisbane district, Australia--
SELECT suburb, 
	TO_CHAR(date, 'Mon YYYY') AS offence_month, 
	MAX(to_char(date, 'yyyy-mm')) AS max_time,
	COUNT(offence_type)
FROM qps_offence
WHERE offence_type LIKE '%Person%'
GROUP BY suburb, offence_month
ORDER BY suburb, max_time;

--kidnapping & abduction offences in North vs South Brisbane district on June 2024, Australia--
SELECT district,
	EXTRACT(YEAR FROM date) AS offence_year, 
	TO_CHAR(date, 'Mon') AS offence_month, 
	SUM(kidnapping_abduction)
FROM qldopendata_offences
GROUP BY district, offence_year, offence_month
ORDER BY offence_year, offence_month;

--Estimated resident population vs count of offences against the person from May 2024 to January 2026 in North Brisbane district, Australia--
SELECT t1.suburb,
	t2.sa2_name, 
	COUNT(t1.offence_type) AS offence_against_the_person_count, 
	t2.erp_2025 AS erp, 
	ROUND(100*COUNT(t1.offence_type)/CAST(t2.erp_2025 AS NUMERIC),2) AS pct,
	RANK()OVER(ORDER BY (100*COUNT(t1.offence_type)/CAST(t2.erp_2025 AS NUMERIC)) DESC) AS pct_rank
FROM qps_offence AS t1
LEFT JOIN abs_erp AS t2
ON t1.suburb = t2.postcode
WHERE t1.offence_type LIKE '%Person%' AND EXTRACT(YEAR from t1.date) = '2025' AND t2.sa2_name IS NOT NULL
GROUP BY t1.suburb, t2.sa2_name, t2.erp_2025
ORDER BY pct_rank;
