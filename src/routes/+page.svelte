<script lang="ts">
	import { Label } from '$lib/components/ui/label/index.js';
	import * as Select from '$lib/components/ui/select/index.js';
	import { Slider } from '$lib/components/ui/slider/index.js';
	import { Switch } from '$lib/components/ui/switch/index.js';
	import { onMount } from 'svelte';

	// Reactive effect to update filters when EQ values change
	$effect(() => {
		filters.forEach((filter, index) => {
			if (filter && eqValues[index] !== undefined) {
				filter.gain.value = eqValues[index];
			}
		});
	});

	// Reactive effect to update frequency shifts
	$effect(() => {
		shiftFilters.forEach((shiftFilter, index) => {
			if (shiftFilter && parseInt(frequencyShifts[index]) !== frequencies[index]) {
				shiftFilter.frequency.value = parseInt(frequencyShifts[index]);
				console.log(`Updated shift filter ${index} to ${frequencyShifts[index]}Hz`);
			}
		});
	});

	// Reactive effect to update playback speed
	$effect(() => {
		if (recordedAudio && isPlaying) {
			recordedAudio.playbackRate = playbackSpeed;
			console.log(`Playback speed changed to ${playbackSpeed.toFixed(1)}x`);
		}
	});

	// Audio state
	let audioContext = $state<AudioContext | null>(null);
	let sourceNode = $state<MediaStreamAudioSourceNode | null>(null);
	let gainNodes = $state<GainNode[]>([]);
	let outputNode = $state<MediaStreamAudioDestinationNode | null>(null);
	let mediaStream = $state<MediaStream | null>(null);

	// Device lists
	let audioInputDevices = $state<MediaDeviceInfo[]>([]);
	let audioOutputDevices = $state<MediaDeviceInfo[]>([]);

	// Selected devices
	let selectedAudioInput = $state<string>('');
	let selectedAudioOutput = $state<string>('');

	// Controls
	let isStreaming = $state(false);
	let isFilteringEnabled = $state(true);
	let isRecording = $state(false);
	let isPlaying = $state(false);
	let playbackSpeed = $state(1.0);

	// Equalizer frequencies and values (500, 1000, 2000, 4000, 8000 Hz)
	const frequencies = [500, 1000, 2000, 4000, 8000];
	let eqValues = $state(frequencies.map(() => 0)); // 0 dB initially

	// Frequency shifting - maps input frequency to output frequency
	let frequencyShifts = $state(frequencies.map((freq) => freq.toString())); // Default to same frequency

	// Biquad filters for each frequency band
	let filters = $state<BiquadFilterNode[]>([]);
	// Additional bandpass filters for frequency shifting
	let shiftFilters = $state<BiquadFilterNode[]>([]);

	// Recording functionality
	let mediaRecorder = $state<MediaRecorder | null>(null);
	let recordedChunks = $state<Blob[]>([]);
	let recordedAudio = $state<HTMLAudioElement | null>(null);
	let recordingUrl = $state<string | null>(null);

	// Derived content for select triggers
	const audioInputTriggerContent = $derived(
		audioInputDevices.find((d) => d.deviceId === selectedAudioInput)?.label || 'Select Audio Input'
	);

	const audioOutputTriggerContent = $derived(
		audioOutputDevices.find((d) => d.deviceId === selectedAudioOutput)?.label ||
			'Select Audio Output'
	);

	onMount(async () => {
		await loadDevices();
		initializeAudioContext();
	});

	async function loadDevices() {
		try {
			// Request permissions first
			const stream = await navigator.mediaDevices.getUserMedia({ audio: true });

			// Stop the temporary stream
			stream.getTracks().forEach((track) => track.stop());
			console.log('Got audio permissions, loading devices...');

			const devices = await navigator.mediaDevices.enumerateDevices();
			console.log('Found devices:', devices.length);

			audioInputDevices = devices.filter((device) => device.kind === 'audioinput');
			audioOutputDevices = devices.filter((device) => device.kind === 'audiooutput');

			console.log(
				'Audio inputs:',
				audioInputDevices.length,
				'Audio outputs:',
				audioOutputDevices.length
			);

			// Set default selections after devices are loaded
			if (audioInputDevices.length > 0) {
				selectedAudioInput = audioInputDevices[0].deviceId;
				console.log('Selected default audio input:', audioInputDevices[0].label);
			}
			if (audioOutputDevices.length > 0) {
				selectedAudioOutput = audioOutputDevices[0].deviceId;
				console.log('Selected default audio output:', audioOutputDevices[0].label);
			}
		} catch (error) {
			console.error('Error loading devices:', error);
		}
	}

	function initializeAudioContext() {
		console.log('Initializing audio context...');
		audioContext = new AudioContext();
		console.log('Audio context created, state:', audioContext.state);

		// Create filters for each frequency band
		filters = frequencies.map((freq, index) => {
			const filter = audioContext!.createBiquadFilter();
			filter.type = 'peaking';
			filter.frequency.value = freq;
			filter.Q.value = 1;
			filter.gain.value = eqValues[index];
			return filter;
		});

		// Create frequency shift filters
		shiftFilters = frequencies.map((freq, index) => {
			const shiftFilter = audioContext!.createBiquadFilter();
			shiftFilter.type = 'bandpass';
			shiftFilter.frequency.value = parseInt(frequencyShifts[index]);
			shiftFilter.Q.value = 2; // Narrower band for frequency shifting
			return shiftFilter;
		});

		// Create output destination
		outputNode = audioContext.createMediaStreamDestination();
		console.log('Audio filters and frequency shifters created');
	}

	// Reactive effect to handle streaming state changes
	$effect(() => {
		console.log('Streaming state changed to:', isStreaming);
		if (isStreaming) {
			startStreaming();
		} else {
			stopStreaming();
		}
	});

	async function startStreaming() {
		if (!audioContext || !selectedAudioInput) {
			console.log('Cannot start streaming - missing audioContext or selectedAudioInput');
			return;
		}

		try {
			// Resume audio context if suspended
			if (audioContext.state === 'suspended') {
				console.log('Resuming suspended audio context...');
				await audioContext.resume();
				console.log('Audio context resumed, state:', audioContext.state);
			}

			// Get media stream with selected device
			console.log('Getting media stream for device:', selectedAudioInput);
			mediaStream = await navigator.mediaDevices.getUserMedia({
				audio: { deviceId: selectedAudioInput ? { exact: selectedAudioInput } : undefined },
				video: false
			});

			// Create source node
			sourceNode = audioContext.createMediaStreamSource(mediaStream);
			console.log('Created audio source node');

			// Connect audio chain
			connectAudioChain();

			console.log('Streaming started successfully');
		} catch (error) {
			console.error('Error starting streaming:', error);
		}
	}

	function stopStreaming() {
		console.log('Stopping streaming...');
		if (mediaStream) {
			mediaStream.getTracks().forEach((track) => track.stop());
			mediaStream = null;
		}

		if (sourceNode) {
			sourceNode.disconnect();
			sourceNode = null;
		}

		console.log('Streaming stopped');
	}

	function connectAudioChain() {
		if (!sourceNode || !outputNode) {
			console.log('Cannot connect audio chain - missing nodes');
			return;
		}

		console.log('Connecting audio chain, filtering enabled:', isFilteringEnabled);
		let currentNode: AudioNode = sourceNode;

		if (isFilteringEnabled && filters.length > 0) {
			// Connect filters with optional frequency shifting
			filters.forEach((filter, index) => {
				currentNode.connect(filter);

				// If frequency shifting is enabled for this band
				if (parseInt(frequencyShifts[index]) !== frequencies[index] && shiftFilters[index]) {
					// Connect EQ filter to shift filter
					filter.connect(shiftFilters[index]);
					currentNode = shiftFilters[index];
				} else {
					currentNode = filter;
				}
			});
			console.log('Connected audio filters with frequency shifting');
		}

		// Connect to output
		currentNode.connect(outputNode);

		// If we have an audio element, connect to it
		if (selectedAudioOutput) {
			currentNode.connect(audioContext!.destination);
		}
		console.log('Audio chain connected');
	}

	// This function is no longer needed as we use reactive effects
	// but keeping for potential future use
	function updateEqualizer(index: number, value: number) {
		eqValues[index] = value;
	}

	// Reactive effect to handle filtering toggle
	$effect(() => {
		// When filtering state changes, reconnect audio chain
		if (sourceNode && outputNode && isStreaming) {
			// Disconnect everything first
			sourceNode.disconnect();
			filters.forEach((filter) => filter.disconnect());

			// Reconnect with new filtering state
			connectAudioChain();
		}
	});

	async function onDeviceChange(deviceType: 'audio-input' | 'audio-output', deviceId: string) {
		if (deviceType === 'audio-input') {
			selectedAudioInput = deviceId;
			if (isStreaming) {
				// Restart streaming with new device
				stopStreaming();
				await startStreaming();
			}
		} else if (deviceType === 'audio-output') {
			selectedAudioOutput = deviceId;
		}
	}

	function onFrequencyShiftChange(bandIndex: number, newFreq: string) {
		frequencyShifts[bandIndex] = newFreq;
		console.log(`Frequency shift for ${frequencies[bandIndex]}Hz band changed to ${newFreq}Hz`);
	}

	function startRecording() {
		if (!outputNode || !outputNode.stream) {
			console.log('Cannot record - no output stream available');
			return;
		}

		try {
			recordedChunks = [];
			mediaRecorder = new MediaRecorder(outputNode.stream, {
				mimeType: 'audio/webm'
			});

			mediaRecorder.ondataavailable = (event) => {
				if (event.data.size > 0) {
					recordedChunks.push(event.data);
				}
			};

			mediaRecorder.onstop = () => {
				const blob = new Blob(recordedChunks, { type: 'audio/webm' });
				if (recordingUrl) {
					URL.revokeObjectURL(recordingUrl);
				}
				recordingUrl = URL.createObjectURL(blob);
				console.log('Recording stopped, blob created');
			};

			mediaRecorder.start();
			isRecording = true;
			console.log('Recording started');
		} catch (error) {
			console.error('Error starting recording:', error);
		}
	}

	function stopRecording() {
		if (mediaRecorder && isRecording) {
			mediaRecorder.stop();
			isRecording = false;
			console.log('Stopping recording...');
		}
	}

	function playRecording() {
		if (!recordingUrl) {
			console.log('No recording available to play');
			return;
		}

		// Stop audio streaming when playing recording
		if (isStreaming) {
			console.log('Stopping audio streaming for playback');
			stopStreaming();
			isStreaming = false;
		}

		if (recordedAudio) {
			recordedAudio.pause();
			recordedAudio.currentTime = 0;
		}

		recordedAudio = new Audio(recordingUrl);
		recordedAudio.onplay = () => {
			isPlaying = true;
		};
		recordedAudio.onpause = () => {
			isPlaying = false;
		};
		recordedAudio.onended = () => {
			isPlaying = false;
		};
		recordedAudio.playbackRate = playbackSpeed;

		recordedAudio.play();
		console.log('Playing recorded audio');
	}

	function stopPlayback() {
		if (recordedAudio) {
			recordedAudio.pause();
			recordedAudio.currentTime = 0;
			isPlaying = false;
		}
	}
</script>

<div class="container mx-auto md:p-8 p-3 max-w-4xl">
	<!-- Device Selection -->
	<div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-8">
		<div>
			<Label class="block text-sm font-medium mb-2">Audio Input</Label>
			<Select.Root
				type="single"
				name="audioInput"
				bind:value={selectedAudioInput}
				onValueChange={(value) => value && onDeviceChange('audio-input', value)}
			>
				<Select.Trigger class="w-full">
					{audioInputTriggerContent}
				</Select.Trigger>
				<Select.Content>
					<Select.Group>
						<Select.Label>Audio Input Devices</Select.Label>
						{#each audioInputDevices as device (device.deviceId)}
							<Select.Item
								value={device.deviceId}
								label={device.label || `Audio Input ${device.deviceId.slice(0, 8)}`}
							>
								{device.label || `Audio Input ${device.deviceId.slice(0, 8)}`}
							</Select.Item>
						{/each}
					</Select.Group>
				</Select.Content>
			</Select.Root>
		</div>

		<div>
			<Label class="block text-sm font-medium mb-2">Audio Output</Label>
			<Select.Root
				type="single"
				name="audioOutput"
				bind:value={selectedAudioOutput}
				onValueChange={(value) => value && onDeviceChange('audio-output', value)}
			>
				<Select.Trigger class="w-full">
					{audioOutputTriggerContent}
				</Select.Trigger>
				<Select.Content>
					<Select.Group>
						<Select.Label>Audio Output Devices</Select.Label>
						{#each audioOutputDevices as device (device.deviceId)}
							<Select.Item
								value={device.deviceId}
								label={device.label || `Audio Output ${device.deviceId.slice(0, 8)}`}
							>
								{device.label || `Audio Output ${device.deviceId.slice(0, 8)}`}
							</Select.Item>
						{/each}
					</Select.Group>
				</Select.Content>
			</Select.Root>
		</div>
	</div>

	<!-- Control Switches -->
	<div class="flex flex-wrap gap-6 mb-8 justify-center">
		<div class="flex items-center space-x-2">
			<Switch id="streaming-switch" bind:checked={isStreaming} />
			<Label for="streaming-switch">Audio Streaming</Label>
		</div>

		<div class="flex items-center space-x-2">
			<Switch id="filtering-switch" bind:checked={isFilteringEnabled} />
			<Label for="filtering-switch">Audio Filtering</Label>
		</div>
	</div>

	<!-- Recording Controls -->
	<div class="flex flex-wrap gap-4 mb-8 justify-center items-center">
		<button
			onclick={isRecording ? stopRecording : startRecording}
			disabled={!isStreaming}
			class="px-3 py-2 text-sm md:px-4 md:py-2 md:text-base rounded-md font-medium transition-colors {isRecording
				? 'bg-red-500 text-white hover:bg-red-600'
				: 'bg-blue-500 text-white hover:bg-blue-600 disabled:bg-gray-300 disabled:cursor-not-allowed'}"
		>
			{isRecording ? '⏹️ Stop Recording' : '🎙️ Record'}
		</button>

		<button
			onclick={isPlaying ? stopPlayback : playRecording}
			disabled={!recordingUrl}
			class="px-3 py-2 text-sm md:px-4 md:py-2 md:text-base rounded-md font-medium transition-colors bg-green-500 text-white hover:bg-green-600 disabled:bg-gray-300 disabled:cursor-not-allowed"
		>
			{isPlaying ? '⏸️ Stop' : '▶️ Play'}
		</button>

		{#if recordingUrl}
			<a
				href={recordingUrl}
				download="filtered-audio.webm"
				class="px-3 py-2 text-sm md:px-4 md:py-2 md:text-base bg-purple-500 text-white rounded-md hover:bg-purple-600 font-medium transition-colors"
			>
				💾 Download
			</a>
		{/if}
	</div>

	<!-- Playback Speed Control -->
	{#if recordingUrl}
		<div class="flex flex-col items-center gap-3 mb-6">
			<Label class="text-sm font-medium">Playback Speed: {playbackSpeed.toFixed(1)}x</Label>

			<!-- Speed Slider -->
			<div class="flex items-center gap-4 w-full max-w-md">
				<span class="text-xs text-gray-500">0.1x</span>
				<Slider
					type="single"
					bind:value={playbackSpeed}
					min={0.1}
					max={2.0}
					step={0.1}
					class="flex-1"
				/>
				<span class="text-xs text-gray-500">2.0x</span>
			</div>
		</div>
	{/if}

	{#if recordingUrl}
		<div class="text-xs text-gray-600 text-center mb-4">
			💡 Playing a recording will automatically stop live audio streaming
		</div>
	{/if}

	<!-- Equalizer -->
	<div class="bg-gray-50 p-6 rounded-lg overflow-auto">
		<div class="flex justify-center items-end space-x-8">
			{#each frequencies as freq, index}
				<div class="flex flex-col items-center min-w-0 flex-shrink-0">
					<!-- Vertical Slider Container -->
					<div class="h-48 md:h-64 flex items-center mb-4">
						<Slider
							type="single"
							orientation="vertical"
							bind:value={eqValues[index]}
							min={-10}
							max={30}
							step={1}
						/>
					</div>

					<!-- Frequency Label -->
					<div class="text-xs md:text-sm font-medium text-center">
						{freq >= 1000 ? `${freq / 1000}kHz` : `${freq}Hz`}
					</div>

					<!-- dB Value -->
					<div class="text-xs text-gray-600 mt-1">
						{eqValues[index] > 0 ? '+' : ''}{eqValues[index]} dB
					</div>

					<!-- Frequency Shift Dropdown -->
					<div class="mt-2">
						<Label class="text-xs text-gray-500 mb-1">Shift to:</Label>
						<Select.Root
							type="single"
							name="freqShift{index}"
							bind:value={frequencyShifts[index]}
							onValueChange={(value) => value && onFrequencyShiftChange(index, value)}
						>
							<Select.Trigger
								class="w-16 md:w-20 h-6 text-xs {parseInt(frequencyShifts[index]) !==
								frequencies[index]
									? 'bg-yellow-100 border-yellow-400'
									: ''}"
							>
								{parseInt(frequencyShifts[index]) >= 1000
									? `${parseInt(frequencyShifts[index]) / 1000}k`
									: `${frequencyShifts[index]}`}Hz
							</Select.Trigger>
							<Select.Content>
								<Select.Group>
									<Select.Label>Target Frequency</Select.Label>
									{#each frequencies as targetFreq (targetFreq)}
										<Select.Item
											value={targetFreq.toString()}
											label={targetFreq >= 1000 ? `${targetFreq / 1000}kHz` : `${targetFreq}Hz`}
										>
											{targetFreq >= 1000 ? `${targetFreq / 1000}kHz` : `${targetFreq}Hz`}
										</Select.Item>
									{/each}
								</Select.Group>
							</Select.Content>
						</Select.Root>
						{#if parseInt(frequencyShifts[index]) !== frequencies[index]}
							<div class="text-xs text-yellow-600 mt-1">
								→ Shifted from {freq >= 1000 ? `${freq / 1000}kHz` : `${freq}Hz`}
							</div>
						{/if}
					</div>
				</div>
			{/each}
		</div>
	</div>

	<!-- Status Information -->
	<div class="mt-8 p-4 bg-blue-50 rounded-lg">
		<h3 class="font-medium mb-2">Status</h3>
		<div class="text-sm space-y-1">
			<div class="flex items-center gap-2">
				Audio Context:
				<span
					class={audioContext?.state === 'running'
						? 'text-green-600 font-medium'
						: audioContext?.state === 'suspended'
							? 'text-yellow-600 font-medium'
							: 'text-red-600 font-medium'}
				>
					{audioContext?.state || 'Not initialized'}
				</span>
			</div>
			<div class="flex items-center gap-2">
				Streaming:
				<span class={isStreaming ? 'text-green-600 font-medium' : 'text-gray-600'}>
					{isStreaming ? 'Active' : 'Inactive'}
				</span>
			</div>
			<div class="flex items-center gap-2">
				Filtering:
				<span class={isFilteringEnabled ? 'text-green-600 font-medium' : 'text-gray-600'}>
					{isFilteringEnabled ? 'Enabled' : 'Disabled'}
				</span>
			</div>
			<div>Sample Rate: {audioContext?.sampleRate || 'N/A'} Hz</div>
			<div>
				Selected Input: {audioInputDevices.find((d) => d.deviceId === selectedAudioInput)?.label ||
					'None'}
			</div>
			<div class="flex items-center gap-2">
				Frequency Shifting:
				<span
					class={frequencyShifts.some((shift, i) => parseInt(shift) !== frequencies[i])
						? 'text-yellow-600 font-medium'
						: 'text-gray-600'}
				>
					{frequencyShifts.filter((shift, i) => parseInt(shift) !== frequencies[i]).length > 0
						? `${frequencyShifts.filter((shift, i) => parseInt(shift) !== frequencies[i]).length} bands shifted`
						: 'None'}
				</span>
			</div>
			<div class="flex items-center gap-2">
				Recording:
				<span
					class={isRecording
						? 'text-red-600 font-medium'
						: recordingUrl
							? 'text-green-600 font-medium'
							: 'text-gray-600'}
				>
					{isRecording ? 'Recording...' : recordingUrl ? 'Ready to play' : 'None'}
				</span>
			</div>
			<div class="flex items-center gap-2">
				Playback:
				<span class={isPlaying ? 'text-green-600 font-medium' : 'text-gray-600'}>
					{isPlaying ? `Playing at ${playbackSpeed.toFixed(1)}x` : 'Stopped'}
				</span>
			</div>
		</div>
	</div>
</div>

<style>
	/* Ensure proper spacing and alignment */
	.container {
		font-family:
			system-ui,
			-apple-system,
			sans-serif;
	}
</style>
