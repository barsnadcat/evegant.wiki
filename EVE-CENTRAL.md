Sample request:

curl -o out.xml -H "Accept: text/xml" -H "Content-Type: application/xml" -X GET "http://api.eve-central.com/api/marketstat?typeid=34&usesystem=30000142"

Output:

	<?xml version='1.0' encoding='utf-8'?>
	<evec_api version="2.0" method="marketstat_xml">
		<marketstat>
			<type id="34">
				<buy>
					<volume>16110565675</volume>
					<avg>5.66</avg>
					<max>5.90</max>
					<min>4.68</min>
					<stddev>0.41</stddev>
					<median>5.71</median>
					<percentile>5.90</percentile>
				</buy>
				<sell>
					<volume>16253054957</volume>
					<avg>6.37</avg>
					<max>10.00</max>
					<min>6.04</min>
					<stddev>0.69</stddev>
					<median>6.20</median>
					<percentile>6.05</percentile>
				</sell>
				<all>
					<volume>32763620632</volume>
					<avg>5.95</avg>
					<max>10.00</max>
					<min>0.50</min>
					<stddev>0.90</stddev>
					<median>5.90</median>
					<percentile>4.26</percentile>
				</all>
			</type>
		</marketstat>
	</evec_api>