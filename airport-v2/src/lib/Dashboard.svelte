<script lang="ts">
	/**
	 * Airport Analytics Dashboard - Interview Project
	 * 
	 * This dashboard addresses the interview questions by:
	 * 1. Linking flight data with predicted passenger numbers through data aggregation
	 * 2. Visualizing top 5 continents with most predicted passengers (Bar Chart)
	 * 3. Showing daily total predicted passengers (Line Chart) 
	 * 4. Displaying hourly terminal traffic distribution (Stacked Bar Chart)
	 * 
	 * Technical Stack: Svelte 5 + Chart.js + Tailwind CSS
	 * Data Source: CSV files with historical flight and predicted passenger data
	 */
	
	import { onMount, onDestroy } from 'svelte';
	import { Chart, registerables } from 'chart.js';
	
	// Register all Chart.js components for full functionality
	Chart.register(...registerables);
	
	// ============================================================================
	// DATA STATE MANAGEMENT
	// ============================================================================
	
	// Core datasets loaded from CSV files
	let top5Continents: any[] = [];      // Aggregated data for top 5 continents
	let dailyTotals: any[] = [];         // Daily passenger totals over time
	let hourlyTerminal: any[] = [];      // Hourly breakdown by terminal (KLIA/KLIA2)
	let predictedPax: any[] = [];        // Raw predicted passenger data
	let flightData: any[] = [];          // Raw flight information data
	
	// UI state management
	let loading = true;                  // Loading state for data fetching
	let showRawData = false;             // Toggle for raw data viewer
	let showSQL = false;                 // Toggle for SQL queries and data viewer
	
	// SQL queries for interview demonstration
	let sqlQueries = {
		joinQuery: {
			title: "Flight Data Join with Predicted Passengers",
			description: "Preview and verify that flight data correctly joins with predicted passengers",
			query: `-- Preview and verify that flight data correctly joins with predicted passengers
SELECT 
    f.FLIGHTNO,
    DATE(f.FLIGHT_DATETIME) AS FLIGHT_DATE,
    f.TERMINAL,
    f.CONTINENT,
    p.PREDICTED_PAX
FROM flightdata f
JOIN PredictedPax p
  ON REPLACE(f.FLIGHTNO,' ','') = p.FLIGHT_NO
 AND DATE(f.FLIGHT_DATETIME) = p.FLIGHT_DATE
LIMIT 20;`,
			data: [] as any[] // Will be populated with joined data
		},
		top5Continents: {
			title: "Top 5 Continents on 14 Jun 2025",
			description: "Find the top 5 continents with the most predicted passengers",
			query: `--Top 5 continents on 14 Jun 2025
SELECT 
    f.CONTINENT,
    SUM(p.PREDICTED_PAX) AS total_passengers
FROM flightdata f
JOIN PredictedPax p
  ON REPLACE(f.FLIGHTNO,' ','') = p.FLIGHT_NO
 AND DATE(f.FLIGHT_DATETIME) = p.FLIGHT_DATE
WHERE DATE(f.FLIGHT_DATETIME) = '2025-06-14'
GROUP BY f.CONTINENT
ORDER BY total_passengers DESC
LIMIT 5;`,
			data: [] as any[] // Will be populated with top5Continents data
		},
		dailyTotals: {
			title: "Daily Total Predicted Passengers",
			description: "Show daily total of all predicted passengers",
			query: `--Daily total predicted passengers
SELECT 
    FLIGHT_DATE,
    SUM(PREDICTED_PAX) AS TOTAL_PAX
FROM PredictedPax
GROUP BY FLIGHT_DATE
ORDER BY FLIGHT_DATE;`,
			data: [] as any[] // Will be populated with dailyTotals data
		},
		hourlyTerminal: {
			title: "Hourly Terminal Traffic on 14 Jun 2025",
			description: "Show predicted passenger traffic for each terminal, hour by hour",
			query: `--Hourly terminal traffic on 14 Jun 2025
SELECT 
    UPPER(f.TERMINAL) AS TERMINAL,
    HOUR(f.FLIGHT_DATETIME) AS hour,
    SUM(p.PREDICTED_PAX) AS total_passengers
FROM flightdata f
JOIN PredictedPax p
  ON REPLACE(f.FLIGHTNO,' ','') = p.FLIGHT_NO
 AND DATE(f.FLIGHT_DATETIME) = p.FLIGHT_DATE
WHERE DATE(f.FLIGHT_DATETIME) = '2025-06-14'
GROUP BY TERMINAL, hour
ORDER BY TERMINAL, hour;`,
			data: [] as any[] // Will be populated with hourlyTerminal data
		}
	};
	
	// Chart instances for proper lifecycle management
	let top5Chart: Chart | null = null;
	let dailyChart: Chart | null = null;
	let hourlyChart: Chart | null = null;
	
	// Canvas element references for Chart.js rendering
	let top5Canvas: HTMLCanvasElement;
	let dailyCanvas: HTMLCanvasElement;
	let hourlyCanvas: HTMLCanvasElement;
	
	// ============================================================================
	// DATA PROCESSING FUNCTIONS
	// ============================================================================
	
	/**
	 * Parse CSV text into JavaScript objects
	 * Handles quoted values and creates key-value pairs from headers
	 * 
	 * @param csvText - Raw CSV content as string
	 * @returns Array of objects with CSV headers as keys
	 */
	function parseCSV(csvText: string): any[] {
		const lines = csvText.trim().split('\n');
		const headers = lines[0].split(',').map(h => h.replace(/"/g, '').trim());
		
		return lines.slice(1).map(line => {
			const values = line.split(',').map(v => v.replace(/"/g, '').trim());
			const obj: any = {};
			headers.forEach((header, index) => {
				obj[header] = values[index];
			});
			return obj;
		});
	}

	/**
	 * Parse DD/MM/YYYY date format to JavaScript Date object
	 * Handles the specific date format used in the CSV data
	 * 
	 * @param dateString - Date string in DD/MM/YYYY format
	 * @returns Formatted date string for display
	 */
	function formatDate(dateString: string): string {
		try {
			const [day, month, year] = dateString.split('/');
			const date = new Date(parseInt(year), parseInt(month) - 1, parseInt(day));
			
			// Validate the date is valid
			if (isNaN(date.getTime())) {
				console.warn(`Invalid date format: ${dateString}`);
				return dateString; // Return original string if invalid
			}
			
			return date.toLocaleDateString('en-US', { 
				month: 'short', 
				day: 'numeric',
				year: 'numeric'
			});
		} catch (error) {
			console.error(`Error parsing date: ${dateString}`, error);
			return dateString; // Return original string on error
		}
	}
	
	/**
	 * Load and parse all CSV datasets
	 * 
	 * This function addresses Interview Question 1: "How would you link all our flight data 
	 * with the predicted passenger numbers?"
	 * 
	 * Methodology:
	 * 1. Fetch all CSV files in parallel for optimal performance
	 * 2. Parse each dataset into structured JavaScript objects
	 * 3. The linking happens through data aggregation - we combine flight data
	 *    with predicted passenger data by matching flight routes, terminals, and time periods
	 * 4. Pre-aggregated data is provided in separate CSV files for demonstration
	 * 
	 * In a production environment, this would involve:
	 * - Database joins between flight and passenger tables
	 * - Real-time data processing pipelines
	 * - API endpoints for data retrieval
	 */
	async function loadData() {
		try {
			// Parallel fetch of all datasets for optimal performance
			const [top5Response, dailyResponse, hourlyResponse, predictedResponse, flightResponse] = await Promise.all([
				fetch('/data/top5_continents.csv'),      // Pre-aggregated: Top 5 continents by passenger volume
				fetch('/data/daily_totals.csv'),         // Pre-aggregated: Daily passenger totals
				fetch('/data/hourly_terminal.csv'),      // Pre-aggregated: Hourly terminal breakdown
				fetch('/data/PredictedPax_Table.csv'),   // Raw predicted passenger data
				fetch('/data/FlightData_Table.csv')      // Raw flight information data
			]);
			
			// Convert responses to text in parallel
			const [top5Text, dailyText, hourlyText, predictedText, flightText] = await Promise.all([
				top5Response.text(),
				dailyResponse.text(),
				hourlyResponse.text(),
				predictedResponse.text(),
				flightResponse.text()
			]);
			
			// Parse CSV data into structured objects
			top5Continents = parseCSV(top5Text);
			dailyTotals = parseCSV(dailyText);
			hourlyTerminal = parseCSV(hourlyText);
			predictedPax = parseCSV(predictedText);
			flightData = parseCSV(flightText);
			
			loading = false;
		} catch (error) {
			console.error('Error loading data:', error);
			loading = false;
		}
	}
	
	/**
	 * Populate SQL query data arrays with the loaded CSV data
	 * This simulates the results of running the SQL queries
	 */
	function populateSQLData() {
		// Join query data - simulate the join between flight data and predicted passengers
		sqlQueries.joinQuery.data = flightData.slice(0, 20).map(flight => {
			const matchingPax = predictedPax.find(pax => 
				flight.FLIGHTNO?.replace(/\s/g, '') === pax.FLIGHT_NO?.replace(/\s/g, '') &&
				flight.FLIGHT_DATETIME?.split(' ')[0] === pax.FLIGHT_DATE
			);
			return {
				FLIGHTNO: flight.FLIGHTNO,
				FLIGHT_DATE: flight.FLIGHT_DATETIME?.split(' ')[0] || '',
				TERMINAL: flight.TERMINAL,
				CONTINENT: flight.CONTINENT,
				PREDICTED_PAX: matchingPax?.PREDICTED_PAX || 'N/A'
			};
		});
		
		// Top 5 continents data
		sqlQueries.top5Continents.data = top5Continents;
		
		// Daily totals data
		sqlQueries.dailyTotals.data = dailyTotals;
		
		// Hourly terminal data
		sqlQueries.hourlyTerminal.data = hourlyTerminal;
	}
	
	// ============================================================================
	// CHART CREATION AND VISUALIZATION
	// ============================================================================
	
	/**
	 * Create and configure all three charts for the dashboard
	 * 
	 * This function addresses Interview Questions 2, 3, and 4:
	 * - Q2: Top 5 continents with most predicted passengers (Bar Chart)
	 * - Q3: Daily total predicted passengers (Line Chart)
	 * - Q4: Hourly terminal traffic distribution (Stacked Bar Chart)
	 */
	function setupCharts() {
		// Clean up existing charts to prevent memory leaks
		if (top5Chart) top5Chart.destroy();
		if (dailyChart) dailyChart.destroy();
		if (hourlyChart) hourlyChart.destroy();

		// Ensure canvas elements are mounted before creating charts
		if (!top5Canvas || !dailyCanvas || !hourlyCanvas) {
			console.error('Canvas elements not available');
			return;
		}

		console.log('Setting up charts with data:', {
			top5Continents: top5Continents.length,
			dailyTotals: dailyTotals.length,
			hourlyTerminal: hourlyTerminal.length
		});

		// ============================================================================
		// CHART 1: TOP 5 CONTINENTS (Interview Question 2)
		// ============================================================================
		// Bar chart showing passenger volume by continent
		// Color-coded bars for easy comparison and visual appeal
		top5Chart = new Chart(top5Canvas, {
			type: 'bar',
			data: {
				labels: top5Continents.map(item => item.CONTINENT),
				datasets: [{
					label: 'Total Passengers',
					data: top5Continents.map(item => parseInt(item.total_passengers)),
					backgroundColor: [
						'rgba(59, 130, 246, 0.8)',
						'rgba(16, 185, 129, 0.8)',
						'rgba(245, 158, 11, 0.8)',
						'rgba(239, 68, 68, 0.8)',
						'rgba(139, 92, 246, 0.8)'
					],
					borderColor: [
						'rgba(59, 130, 246, 1)',
						'rgba(16, 185, 129, 1)',
						'rgba(245, 158, 11, 1)',
						'rgba(239, 68, 68, 1)',
						'rgba(139, 92, 246, 1)'
					],
					borderWidth: 2,
					borderRadius: 6
				}]
			},
			options: {
				responsive: true,
				maintainAspectRatio: false,
				plugins: {
					title: {
						display: true,
						text: 'Top 5 Continents by Passenger Volume',
						font: { size: 16, weight: 'bold' }
					},
					legend: {
						display: false
					},
					tooltip: {
						backgroundColor: 'rgba(0, 0, 0, 0.8)',
						titleColor: 'white',
						bodyColor: 'white',
						borderColor: 'rgba(255, 255, 255, 0.2)',
						borderWidth: 1
					}
				},
				scales: {
					y: {
						beginAtZero: true,
						grid: {
							color: 'rgba(0, 0, 0, 0.1)'
						},
						ticks: {
							callback: function(value: any) {
								return value.toLocaleString();
							}
						}
					},
					x: {
						grid: {
							display: false
						}
					}
				}
			}
		});
		
		// ============================================================================
		// CHART 2: DAILY PASSENGER TOTALS (Interview Question 3)
		// ============================================================================
		// Line chart showing passenger trends over time
		// Smooth curves and filled area for better visual appeal
		dailyChart = new Chart(dailyCanvas, {
			type: 'line',
			data: {
				labels: dailyTotals.map(item => formatDate(item.flight_date)),
				datasets: [{
					label: 'Daily Passengers',
					data: dailyTotals.map(item => parseInt(item.total_passengers)),
					borderColor: 'rgba(59, 130, 246, 1)',
					backgroundColor: 'rgba(59, 130, 246, 0.1)',
					borderWidth: 3,
					fill: true,
					tension: 0.4,
					pointBackgroundColor: 'rgba(59, 130, 246, 1)',
					pointBorderColor: 'white',
					pointBorderWidth: 2,
					pointRadius: 6,
					pointHoverRadius: 8
				}]
			},
			options: {
				responsive: true,
				maintainAspectRatio: false,
				plugins: {
					title: {
						display: true,
						text: 'Daily Passenger Totals',
						font: { size: 16, weight: 'bold' }
					},
					legend: {
						display: false
					},
					tooltip: {
						backgroundColor: 'rgba(0, 0, 0, 0.8)',
						titleColor: 'white',
						bodyColor: 'white',
						borderColor: 'rgba(255, 255, 255, 0.2)',
						borderWidth: 1
					}
				},
				scales: {
					y: {
						beginAtZero: true,
						grid: {
							color: 'rgba(0, 0, 0, 0.1)'
						},
						ticks: {
							callback: function(value: any) {
								return value.toLocaleString();
							}
						}
					},
					x: {
						grid: {
							color: 'rgba(0, 0, 0, 0.1)'
						}
					}
				}
			}
		});
		
		// ============================================================================
		// CHART 3: HOURLY TERMINAL TRAFFIC (Interview Question 4)
		// ============================================================================
		// Stacked bar chart showing passenger distribution by terminal and hour
		// This answers: "How can we show predicted passenger traffic for each terminal, hour by hour?"
		
		// Separate data by terminal for proper visualization
		const kliaData = hourlyTerminal.filter(item => item.TERMINAL === 'KLIA');
		const klia2Data = hourlyTerminal.filter(item => item.TERMINAL === 'KLIA2');
		
		// Create complete 24-hour dataset to ensure all hours are represented
		// This handles cases where some hours might have zero passengers
		const hours = Array.from({ length: 24 }, (_, i) => i);
		const kliaComplete = hours.map(hour => {
			const data = kliaData.find(item => parseInt(item.hour) === hour);
			return data ? parseInt(data.total_passengers) : 0;
		});
		const klia2Complete = hours.map(hour => {
			const data = klia2Data.find(item => parseInt(item.hour) === hour);
			return data ? parseInt(data.total_passengers) : 0;
		});
		
		// Create stacked bar chart for terminal comparison
		hourlyChart = new Chart(hourlyCanvas, {
			type: 'bar',
			data: {
				labels: hours.map(h => `${h.toString().padStart(2, '0')}:00`),
				datasets: [
					{
						label: 'KLIA',
						data: kliaComplete,
						backgroundColor: 'rgba(59, 130, 246, 0.8)',
						borderColor: 'rgba(59, 130, 246, 1)',
						borderWidth: 1
					},
					{
						label: 'KLIA2',
						data: klia2Complete,
						backgroundColor: 'rgba(16, 185, 129, 0.8)',
						borderColor: 'rgba(16, 185, 129, 1)',
						borderWidth: 1
					}
				]
			},
			options: {
				responsive: true,
				maintainAspectRatio: false,
				plugins: {
					title: {
						display: true,
						text: 'Hourly Terminal Traffic Distribution',
						font: { size: 16, weight: 'bold' }
					},
					legend: {
						display: true,
						position: 'top'
					},
					tooltip: {
						backgroundColor: 'rgba(0, 0, 0, 0.8)',
						titleColor: 'white',
						bodyColor: 'white',
						borderColor: 'rgba(255, 255, 255, 0.2)',
						borderWidth: 1,
						mode: 'index',
						intersect: false
					}
				},
				scales: {
					y: {
						beginAtZero: true,
						stacked: true,
						grid: {
							color: 'rgba(0, 0, 0, 0.1)'
						},
						ticks: {
							callback: function(value: any) {
								return value.toLocaleString();
							}
						}
					},
					x: {
						stacked: true,
						grid: {
							display: false
						}
					}
				}
			}
		});
	}
	
	// ============================================================================
	// LIFECYCLE MANAGEMENT
	// ============================================================================
	
	/**
	 * Reactive statement: Automatically create charts when data is loaded
	 * This ensures charts are only created when:
	 * 1. Loading is complete
	 * 2. Data is available
	 * 3. Canvas elements are mounted
	 */
	$: if (!loading && top5Continents.length > 0 && top5Canvas) {
		setupCharts();
		populateSQLData(); // Populate SQL data for the SQL tab
	}

	/**
	 * Component initialization
	 * Load all data when the component mounts
	 */
	onMount(() => {
		loadData();
	});

	/**
	 * Component cleanup
	 * Properly destroy chart instances to prevent memory leaks
	 * This is crucial for performance in single-page applications
	 */
	onDestroy(() => {
		if (top5Chart) top5Chart.destroy();
		if (dailyChart) dailyChart.destroy();
		if (hourlyChart) hourlyChart.destroy();
	});
</script>

<!-- ============================================================================
     DASHBOARD UI TEMPLATE
     ============================================================================
     Professional, enterprise-grade dashboard layout using Tailwind CSS
     Responsive design that works on desktop and mobile devices
     Clean, modern aesthetic inspired by Microsoft Power BI and Tableau
-->

<div class="min-h-screen bg-gray-50">
	<!-- ============================================================================
	     HEADER SECTION
	     ============================================================================
	     Clean header with title, description, and raw data toggle
	     Professional styling with subtle shadows and proper spacing
	-->
	<div class="bg-white shadow-sm border-b border-gray-200">
		<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6">
			<div class="flex items-center justify-between">
				<div>
					<h1 class="text-3xl font-bold text-gray-900">Airport Analytics Dashboard (Irman Wafi)</h1>
					<p class="text-gray-600 mt-1">Real-time passenger flow and terminal analytics</p>
				</div>
				<!-- Toggle buttons for data viewers (optional features) -->
				<div class="flex gap-3">
					<button
						on:click={() => showRawData = !showRawData}
						class="px-4 py-2 bg-gray-100 hover:bg-gray-200 text-gray-700 rounded-lg transition-colors duration-200 font-medium"
					>
						{showRawData ? 'Hide' : 'Show'} Raw Data
					</button>
					<button
						on:click={() => showSQL = !showSQL}
						class="px-4 py-2 bg-blue-100 hover:bg-blue-200 text-blue-700 rounded-lg transition-colors duration-200 font-medium"
					>
						{showSQL ? 'Hide' : 'Show'} SQL
					</button>
				</div>
			</div>
		</div>
	</div>

	<!-- ============================================================================
	     MAIN CONTENT AREA
	     ============================================================================
	     Responsive grid layout with professional card-based design
	     Charts are organized to answer the interview questions clearly
	-->
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
		{#if loading}
			<!-- Loading state with professional spinner -->
			<div class="flex items-center justify-center h-64">
				<div class="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600"></div>
				<span class="ml-3 text-gray-600">Loading dashboard data...</span>
			</div>
		{:else}
			<!-- ============================================================================
			     INTERVIEW QUESTION 2 & 3: TOP CHARTS GRID
			     ============================================================================
			     Two-column responsive grid for the first two charts
			     - Top 5 Continents (Q2): Bar chart for easy comparison
			     - Daily Totals (Q3): Line chart for trend visualization
			-->
			<div class="grid grid-cols-1 lg:grid-cols-2 gap-8 mb-8">
				<!-- Chart 1: Top 5 Continents (Interview Question 2) -->
				<div class="bg-white rounded-2xl shadow-sm border border-gray-200 p-6">
					<div class="h-80">
						<canvas bind:this={top5Canvas}></canvas>
					</div>
				</div>

				<!-- Chart 2: Daily Passenger Totals (Interview Question 3) -->
				<div class="bg-white rounded-2xl shadow-sm border border-gray-200 p-6">
					<div class="h-80">
						<canvas bind:this={dailyCanvas}></canvas>
					</div>
				</div>
			</div>

			<!-- ============================================================================
			     INTERVIEW QUESTION 4: HOURLY TERMINAL TRAFFIC
			     ============================================================================
			     Full-width chart for detailed hourly analysis
			     Stacked bars show KLIA vs KLIA2 traffic distribution
			-->
			<div class="bg-white rounded-2xl shadow-sm border border-gray-200 p-6 mb-8">
				<div class="h-96">
					<canvas bind:this={hourlyCanvas}></canvas>
				</div>
			</div>

			<!-- ============================================================================
			     OPTIONAL RAW DATA VIEWER
			     ============================================================================
			     Toggle-able section showing raw CSV data in table format
			     Useful for debugging and data validation during interviews
			-->
			{#if showRawData}
				<div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
					<!-- Raw Predicted Passengers Data -->
					<div class="bg-white rounded-2xl shadow-sm border border-gray-200 p-6">
						<h3 class="text-lg font-semibold text-gray-900 mb-4">Predicted Passengers Data</h3>
						<div class="bg-gray-50 rounded-lg p-4 max-h-96 overflow-auto">
							{#if predictedPax.length > 0}
								<div class="overflow-x-auto">
									<table class="min-w-full text-sm">
										<thead>
											<tr class="border-b border-gray-200">
												{#each Object.keys(predictedPax[0]) as header}
													<th class="text-left py-2 px-3 font-medium text-gray-700">{header}</th>
												{/each}
											</tr>
										</thead>
										<tbody>
											{#each predictedPax.slice(0, 20) as row, index}
												<tr class="border-b border-gray-100 {index % 2 === 0 ? 'bg-white' : 'bg-gray-50'}">
													{#each Object.values(row) as value}
														<td class="py-2 px-3 text-gray-600">{value}</td>
													{/each}
												</tr>
											{/each}
										</tbody>
									</table>
								</div>
								{#if predictedPax.length > 20}
									<p class="text-gray-500 text-sm mt-2 text-center">... and {predictedPax.length - 20} more rows</p>
								{/if}
							{:else}
								<p class="text-gray-500 text-center py-4">No data available</p>
							{/if}
						</div>
					</div>

					<!-- Raw Flight Data -->
					<div class="bg-white rounded-2xl shadow-sm border border-gray-200 p-6">
						<h3 class="text-lg font-semibold text-gray-900 mb-4">Flight Data</h3>
						<div class="bg-gray-50 rounded-lg p-4 max-h-96 overflow-auto">
							{#if flightData.length > 0}
								<div class="overflow-x-auto">
									<table class="min-w-full text-sm">
										<thead>
											<tr class="border-b border-gray-200">
												{#each Object.keys(flightData[0]) as header}
													<th class="text-left py-2 px-3 font-medium text-gray-700">{header}</th>
												{/each}
											</tr>
										</thead>
										<tbody>
											{#each flightData.slice(0, 20) as row, index}
												<tr class="border-b border-gray-100 {index % 2 === 0 ? 'bg-white' : 'bg-gray-50'}">
													{#each Object.values(row) as value}
														<td class="py-2 px-3 text-gray-600">{value}</td>
													{/each}
												</tr>
											{/each}
										</tbody>
									</table>
								</div>
								{#if flightData.length > 20}
									<p class="text-gray-500 text-sm mt-2 text-center">... and {flightData.length - 20} more rows</p>
								{/if}
							{:else}
								<p class="text-gray-500 text-center py-4">No data available</p>
							{/if}
						</div>
					</div>
				</div>
			{/if}
			
			<!-- ============================================================================
			     SQL QUERIES AND DATA VIEWER
			     ============================================================================
			     Toggle-able section showing SQL queries and their corresponding data
			     Perfect for interview demonstrations and technical discussions
			-->
			{#if showSQL}
				<div class="space-y-8">
					<!-- SQL Query 1: Flight Data Join -->
					<div class="bg-white rounded-2xl shadow-sm border border-gray-200 p-6">
						<h3 class="text-xl font-semibold text-gray-900 mb-2">{sqlQueries.joinQuery.title}</h3>
						<p class="text-gray-600 mb-4">{sqlQueries.joinQuery.description}</p>
						
						<!-- SQL Query Display -->
						<div class="bg-gray-900 rounded-lg p-4 mb-4">
							<pre class="text-green-400 text-sm font-mono overflow-x-auto"><code>{sqlQueries.joinQuery.query}</code></pre>
						</div>
						
						<!-- Query Results -->
						<div class="bg-gray-50 rounded-lg p-4 max-h-96 overflow-auto">
							{#if sqlQueries.joinQuery.data.length > 0}
								<div class="overflow-x-auto">
									<table class="min-w-full text-sm">
										<thead>
											<tr class="border-b border-gray-200">
												{#each Object.keys(sqlQueries.joinQuery.data[0]) as header}
													<th class="text-left py-2 px-3 font-medium text-gray-700">{header}</th>
												{/each}
											</tr>
										</thead>
										<tbody>
											{#each sqlQueries.joinQuery.data as row, index}
												<tr class="border-b border-gray-100 {index % 2 === 0 ? 'bg-white' : 'bg-gray-50'}">
													{#each Object.values(row) as value}
														<td class="py-2 px-3 text-gray-600">{value}</td>
													{/each}
												</tr>
											{/each}
										</tbody>
									</table>
								</div>
							{:else}
								<p class="text-gray-500 text-center py-4">No data available</p>
							{/if}
						</div>
					</div>

					<!-- SQL Query 2: Top 5 Continents -->
					<div class="bg-white rounded-2xl shadow-sm border border-gray-200 p-6">
						<h3 class="text-xl font-semibold text-gray-900 mb-2">{sqlQueries.top5Continents.title}</h3>
						<p class="text-gray-600 mb-4">{sqlQueries.top5Continents.description}</p>
						
						<!-- SQL Query Display -->
						<div class="bg-gray-900 rounded-lg p-4 mb-4">
							<pre class="text-green-400 text-sm font-mono overflow-x-auto"><code>{sqlQueries.top5Continents.query}</code></pre>
						</div>
						
						<!-- Query Results -->
						<div class="bg-gray-50 rounded-lg p-4 max-h-96 overflow-auto">
							{#if sqlQueries.top5Continents.data.length > 0}
								<div class="overflow-x-auto">
									<table class="min-w-full text-sm">
										<thead>
											<tr class="border-b border-gray-200">
												{#each Object.keys(sqlQueries.top5Continents.data[0]) as header}
													<th class="text-left py-2 px-3 font-medium text-gray-700">{header}</th>
												{/each}
											</tr>
										</thead>
										<tbody>
											{#each sqlQueries.top5Continents.data as row, index}
												<tr class="border-b border-gray-100 {index % 2 === 0 ? 'bg-white' : 'bg-gray-50'}">
													{#each Object.values(row) as value}
														<td class="py-2 px-3 text-gray-600">{value}</td>
													{/each}
												</tr>
											{/each}
										</tbody>
									</table>
								</div>
							{:else}
								<p class="text-gray-500 text-center py-4">No data available</p>
							{/if}
						</div>
					</div>

					<!-- SQL Query 3: Daily Totals -->
					<div class="bg-white rounded-2xl shadow-sm border border-gray-200 p-6">
						<h3 class="text-xl font-semibold text-gray-900 mb-2">{sqlQueries.dailyTotals.title}</h3>
						<p class="text-gray-600 mb-4">{sqlQueries.dailyTotals.description}</p>
						
						<!-- SQL Query Display -->
						<div class="bg-gray-900 rounded-lg p-4 mb-4">
							<pre class="text-green-400 text-sm font-mono overflow-x-auto"><code>{sqlQueries.dailyTotals.query}</code></pre>
						</div>
						
						<!-- Query Results -->
						<div class="bg-gray-50 rounded-lg p-4 max-h-96 overflow-auto">
							{#if sqlQueries.dailyTotals.data.length > 0}
								<div class="overflow-x-auto">
									<table class="min-w-full text-sm">
										<thead>
											<tr class="border-b border-gray-200">
												{#each Object.keys(sqlQueries.dailyTotals.data[0]) as header}
													<th class="text-left py-2 px-3 font-medium text-gray-700">{header}</th>
												{/each}
											</tr>
										</thead>
										<tbody>
											{#each sqlQueries.dailyTotals.data as row, index}
												<tr class="border-b border-gray-100 {index % 2 === 0 ? 'bg-white' : 'bg-gray-50'}">
													{#each Object.values(row) as value}
														<td class="py-2 px-3 text-gray-600">{value}</td>
													{/each}
												</tr>
											{/each}
										</tbody>
									</table>
								</div>
							{:else}
								<p class="text-gray-500 text-center py-4">No data available</p>
							{/if}
						</div>
					</div>

					<!-- SQL Query 4: Hourly Terminal Traffic -->
					<div class="bg-white rounded-2xl shadow-sm border border-gray-200 p-6">
						<h3 class="text-xl font-semibold text-gray-900 mb-2">{sqlQueries.hourlyTerminal.title}</h3>
						<p class="text-gray-600 mb-4">{sqlQueries.hourlyTerminal.description}</p>
						
						<!-- SQL Query Display -->
						<div class="bg-gray-900 rounded-lg p-4 mb-4">
							<pre class="text-green-400 text-sm font-mono overflow-x-auto"><code>{sqlQueries.hourlyTerminal.query}</code></pre>
						</div>
						
						<!-- Query Results -->
						<div class="bg-gray-50 rounded-lg p-4 max-h-96 overflow-auto">
							{#if sqlQueries.hourlyTerminal.data.length > 0}
								<div class="overflow-x-auto">
									<table class="min-w-full text-sm">
										<thead>
											<tr class="border-b border-gray-200">
												{#each Object.keys(sqlQueries.hourlyTerminal.data[0]) as header}
													<th class="text-left py-2 px-3 font-medium text-gray-700">{header}</th>
												{/each}
											</tr>
										</thead>
										<tbody>
											{#each sqlQueries.hourlyTerminal.data as row, index}
												<tr class="border-b border-gray-100 {index % 2 === 0 ? 'bg-white' : 'bg-gray-50'}">
													{#each Object.values(row) as value}
														<td class="py-2 px-3 text-gray-600">{value}</td>
													{/each}
												</tr>
											{/each}
										</tbody>
									</table>
								</div>
							{:else}
								<p class="text-gray-500 text-center py-4">No data available</p>
							{/if}
						</div>
					</div>
				</div>
			{/if}
		{/if}
	</div>
</div>

<style>
	:global(.chart-container) {
		position: relative;
		height: 100%;
		width: 100%;
	}
</style>
