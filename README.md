# Hotel-management-system
import java.time.LocalDate;
import java.util.*;

// 1. Room Parent Class
abstract class Room {
    int roomNumber;
    double baseRate;

    Room(int roomNumber, double baseRate) {
        this.roomNumber = roomNumber;
        this.baseRate = baseRate;
    }

    abstract String getRoomType();

    abstract String getAmenities();
}

// 2. Room Subclasses
class Standard extends Room {
    Standard(int roomNumber) {
        super(roomNumber, 2000);
    }

    String getRoomType() {
        return "Standard";
    }

    String getAmenities() {
        return "WiFi, TV";
    }
}

class Deluxe extends Room {
    Deluxe(int roomNumber) {
        super(roomNumber, 3500);
    }

    String getRoomType() {
        return "Deluxe";
    }

    String getAmenities() {
        return "WiFi, TV, Mini Bar";
    }
}

class Suite extends Room {
    Suite(int roomNumber) {
        super(roomNumber, 6000);
    }

    String getRoomType() {
        return "Suite";
    }

    String getAmenities() {
        return "WiFi, TV, Mini Bar, Jacuzzi";
    }
}

// 3. Hotel Branch
class Hotel {
    String branchName;
    List<Room> rooms = new ArrayList<>();

    Hotel(String branchName) {
        this.branchName = branchName;
    }

    void addRoom(Room room) {
        rooms.add(room);
    }
}

// 4. Pricing Strategy Interface
interface PricingStrategy {
    double calculatePrice(double price);
}

// Seasonal Pricing
class SeasonalPricing implements PricingStrategy {
    public double calculatePrice(double price) {
        return price * 1.20; // 20% increase
    }
}

// Loyalty Discount
class LoyaltyDiscount implements PricingStrategy {
    public double calculatePrice(double price) {
        return price * 0.90; // 10% discount
    }
}

// Normal Pricing
class NormalPricing implements PricingStrategy {
    public double calculatePrice(double price) {
        return price;
    }
}

// 5. Reservation Class
class Reservation {
    String guestName;
    Room room;
    LocalDate checkIn;
    LocalDate checkOut;
    boolean checkedIn = false;
    boolean checkedOut = false;

    double serviceCharges = 0;

    Reservation(String guestName, Room room,
                LocalDate checkIn, LocalDate checkOut) {
        this.guestName = guestName;
        this.room = room;
        this.checkIn = checkIn;
        this.checkOut = checkOut;
    }

    // Add services
    void addService(String service) {
        switch (service.toLowerCase()) {
            case "laundry":
                serviceCharges += 300;
                break;
            case "room service":
                serviceCharges += 500;
                break;
            case "spa":
                serviceCharges += 1000;
                break;
            default:
                System.out.println("Invalid service!");
        }
    }

    void checkIn() {
        if (!checkedIn && !checkedOut) {
            checkedIn = true;
            System.out.println(guestName + " checked in.");
        } else {
            System.out.println("Cannot check in.");
        }
    }

    void checkOut() {
        if (checkedIn && !checkedOut) {
            checkedOut = true;
            System.out.println(guestName + " checked out.");
        } else {
            System.out.println("Cannot check out.");
        }
    }

    double generateBill(PricingStrategy strategy) {
        long days = java.time.temporal.ChronoUnit.DAYS
                .between(checkIn, checkOut);

        double roomCost = room.baseRate * days;
        roomCost = strategy.calculatePrice(roomCost);

        return roomCost + serviceCharges;
    }
}

// 6. Booking System
class BookingSystem {
    List<Hotel> hotels = new ArrayList<>();
    List<Reservation> reservations = new ArrayList<>();

    void addHotel(Hotel hotel) {
        hotels.add(hotel);
    }

    // Check overlapping reservations
    boolean isAvailable(Room room, LocalDate start, LocalDate end) {
        for (Reservation r : reservations) {
            if (r.room == room) {
                boolean overlap =
                    start.isBefore(r.checkOut) &&
                    end.isAfter(r.checkIn);

                if (overlap) {
                    return false;
                }
            }
        }
        return true;
    }

    // Search available rooms by type and date
    void searchRooms(String type, LocalDate start, LocalDate end) {
        for (Hotel hotel : hotels) {
            for (Room room : hotel.rooms) {
                if (room.getRoomType().equalsIgnoreCase(type)
                        && isAvailable(room, start, end)) {
                    System.out.println(
                        hotel.branchName + " - Room " +
                        room.roomNumber + " - " +
                        room.getAmenities()
                    );
                }
            }
        }
    }

    // Make reservation
    Reservation bookRoom(String guest, Room room,
                         LocalDate start, LocalDate end) {

        if (!start.isBefore(end)) {
            System.out.println("Invalid dates!");
            return null;
        }

        if (isAvailable(room, start, end)) {
            Reservation r = new Reservation(
                guest, room, start, end
            );

            reservations.add(r);
            System.out.println("Booking successful!");
            return r;
        }

        System.out.println("Room is not available!");
        return null;
    }
}

// 7. Main Class
public class C0C1C8{
    public static void main(String[] args) {

        BookingSystem system = new BookingSystem();

        // Create hotel branches
        Hotel hotel1 = new Hotel("Hyderabad Branch");
        Hotel hotel2 = new Hotel("Bangalore Branch");

        // Add rooms
        hotel1.addRoom(new Standard(101));
        hotel1.addRoom(new Deluxe(102));
        hotel1.addRoom(new Suite(103));

        hotel2.addRoom(new Standard(201));
        hotel2.addRoom(new Deluxe(202));

        system.addHotel(hotel1);
        system.addHotel(hotel2);

        // Guest booking dates
        LocalDate in = LocalDate.of(2026, 12, 10);
        LocalDate out = LocalDate.of(2026, 12, 13);

        // Search rooms
        System.out.println("Available Standard Rooms:");
        system.searchRooms("Standard", in, out);

        // Book a room
        Room room = hotel1.rooms.get(0);

        Reservation booking = system.bookRoom(
            "Rahul", room, in, out
        );

        if (booking != null) {

            // Add services
            booking.addService("Laundry");
            booking.addService("Spa");
            booking.addService("Room Service");

            // Check-in
            booking.checkIn();

            // Generate bill using pricing strategy
            PricingStrategy pricing = new SeasonalPricing();

            // Check-out
            booking.checkOut();

            double bill = booking.generateBill(pricing);

            System.out.println("\n----- FINAL BILL -----");
            System.out.println("Guest: " + booking.guestName);
            System.out.println("Room: " + booking.room.getRoomType());
            System.out.println("Room Number: " + booking.room.roomNumber);
            System.out.println("Service Charges: " + booking.serviceCharges);
            System.out.println("Total Amount: Rs. " + bill);
        }
    }
}
