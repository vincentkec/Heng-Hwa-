# Heng-Hwa-
import 'package:flutter/material.dart';
import 'package:firebase_auth/firebase_auth.dart';
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:geolocator/geolocator.dart';
import 'package:intl/intl.dart';

class CheckInScreen extends StatefulWidget {
  const CheckInScreen({Key? key}) : super(key: key);

  @override
  State<CheckInScreen> createState() => _CheckInScreenState();
}

class _CheckInScreenState extends State<CheckInScreen> {
  // Office/Site Location Coordinates & Allowed Radius (in meters)
  final double siteLatitude = 1.3521; // Example: Singapore latitude
  final double siteLongitude = 103.8198; // Example: Singapore longitude
  final double allowedRadiusMeters = 200.0;

  bool _isLoading = false;
  String _statusMessage = 'Tap Check In to record your attendance.';
  Map<String, dynamic>? _todayRecord;

  @override
  void initState() {
    super.initState();
    _fetchTodayAttendance();
  }

  // Check if user has already checked in/out today
  Future<void> _fetchTodayAttendance() async {
    final user = FirebaseAuth.instance.currentUser;
    if (user == null) return;

    final todayStr = DateFormat('yyyy-MM-dd').format(DateTime.now());

    final doc = await FirebaseFirestore.instance
        .collection('users')
        .doc(user.uid)
        .collection('attendance')
        .doc(todayStr)
        .get();

    if (doc.exists) {
      setState(() {
        _todayRecord = doc.data();
      });
    }
  }

  // Main Check-In / Check-Out Handler
  Future<void> _handleAttendance(bool isCheckIn) async {
    setState(() {
      _isLoading = true;
      _statusMessage = 'Fetching GPS location...';
    });

    try {
      final user = FirebaseAuth.instance.currentUser;
      if (user == null) {
        throw Exception('User is not logged in.');
      }

      // 1. Get user position
      Position position = await _determinePosition();

      // 2. Validate Geofence (Distance check)
      double distanceInMeters = Geolocator.distanceBetween(
        position.latitude,
        position.longitude,
        siteLatitude,
        siteLongitude,
      );

      if (distanceInMeters > allowedRadiusMeters) {
        throw Exception(
          'You are ${distanceInMeters.round()}m away from the site. Must be within ${allowedRadiusMeters.round()}m.',
        );
      }

      // 3. Reject Mock/Fake Location (Android security check)
      if (position.isMocked) {
        throw Exception('Mock/Fake GPS detected. Please turn off fake location apps.');
      }

      // 4. Save to Firestore
      final todayStr = DateFormat('yyyy-MM-dd').format(DateTime.now());
      final attendanceDocRef = FirebaseFirestore.instance
          .collection('users')
          .doc(user.uid)
          .collection('attendance')
          .doc(todayStr);

      if (isCheckIn) {
        await attendanceDocRef.set({
          'userId': user.uid,
          'date': todayStr,
          'checkInTime': FieldValue.serverTimestamp(), // Uses server time to prevent tampering
          'checkInLat': position.latitude,
          'checkInLng': position.longitude,
          'status': 'Present',
        }, SetOptions(merge: true));
      } else {
        await attendanceDocRef.update({
          'checkOutTime': FieldValue.serverTimestamp(),
          'checkOutLat': position.latitude,
          'checkOutLng': position.longitude,
        });
      }

      setState(() {
        _statusMessage = isCheckIn ? 'Successfully Checked In!' : 'Successfully Checked Out!';
      });

      await _fetchTodayAttendance();
    } catch (e) {
      setState(() {
        _statusMessage = e.toString().replaceAll('Exception: ', '');
      });
    } finally {
      setState(() {
        _isLoading = false;
      });
    }
  }

  // Helper method to request location permissions and get current position
  Future<Position> _determinePosition() async {
    bool serviceEnabled;
    LocationPermission permission;

    serviceEnabled = await Geolocator.isLocationServiceEnabled();
    if (!serviceEnabled) {
      throw Exception('Location services are disabled on your device.');
    }

    permission = await Geolocator.checkPermission();
    if (permission == LocationPermission.denied) {
      permission = await Geolocator.requestPermission();
      if (permission == LocationPermission.denied) {
        throw Exception('Location permissions were denied.');
      }
    }

    if (permission == LocationPermission.deniedForever) {
      throw Exception('Location permissions are permanently denied in device settings.');
    }

    return await Geolocator.getCurrentPosition(
      desiredAccuracy: LocationAccuracy.high,
    );
  }

  @override
  Widget build(BuildContext context) {
    final checkInTime = _todayRecord?['checkInTime'] as Timestamp?;
    final checkOutTime = _todayRecord?['checkOutTime'] as Timestamp?;

    return Scaffold(
      appBar: AppBar(
        title: const Text('Daily Attendance'),
        centerTitle: true,
      ),
      body: Padding(
        padding: const EdgeInsets.all(20.0),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            // Time & Date Display
            Card(
              elevation: 3,
              child: Padding(
                padding: const EdgeInsets.all(16.0),
                child: Column(
                  children: [
                    Text(
                      DateFormat('EEEE, dd MMMM yyyy').format(DateTime.now()),
                      style: const TextStyle(fontSize: 16, fontWeight: FontWeight.bold),
                    ),
                    const SizedBox(height: 10),
                    Row(
                      mainAxisAlignment: MainAxisAlignment.spaceAround,
                      children: [
                        _buildTimeColumn('Check In', checkInTime),
                        _buildTimeColumn('Check Out', checkOutTime),
                      ],
                    ),
                  ],
                ),
              ),
            ),
            const SizedBox(height: 30),

            // Action Buttons
            if (_isLoading)
              const Center(child: CircularProgressIndicator())
            else ...[
              ElevatedButton.icon(
                icon: const Icon(Icons.login),
                label: const Text('CHECK IN'),
                style: ElevatedButton.styleFrom(
                  padding: const EdgeInsets.symmetric(vertical: 15),
                  backgroundColor: Colors.green,
                  foregroundColor: Colors.white,
                ),
                onPressed: checkInTime != null ? null : () => _handleAttendance(true),
              ),
              const SizedBox(height: 15),
              ElevatedButton.icon(
                icon: const Icon(Icons.logout),
                label: const Text('CHECK OUT'),
                style: ElevatedButton.styleFrom(
                  padding: const EdgeInsets.symmetric(vertical: 15),
                  backgroundColor: Colors.orange,
                  foregroundColor: Colors.white,
                ),
                onPressed: (checkInTime == null || checkOutTime != null)
                    ? null
                    : () => _handleAttendance(false),
              ),
            ],

            const SizedBox(height: 25),

            // Status Message Display
            Text(
              _statusMessage,
              textAlign: TextAlign.center,
              style: TextStyle(
                color: _statusMessage.contains('Successfully') ? Colors.green : Colors.red,
                fontWeight: FontWeight.w500,
              ),
            ),
          ],
        ),
      ),
    );
  }

  Widget _buildTimeColumn(String title, Timestamp? timestamp) {
    final formattedTime = timestamp != null
        ? DateFormat('hh:mm a').format(timestamp.toDate())
        : '--:--';

    return Column(
      children: [
        Text(title, style: const TextStyle(color: Colors.grey)),
        const SizedBox(height: 5),
        Text(
          formattedTime,
          style: const TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
        ),
      ],
    );
  }
}

