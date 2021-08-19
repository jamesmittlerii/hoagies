# Integrating CarPlay with Your Quick-Ordering App

Configure your food-ordering app to work with CarPlay.

## Overview

CarPlay Quick-Ordering is a sample quick-ordering app that demonstrates how to display custom ordering options in a vehicle that has CarPlay enabled. The sample app integrates with the CarPlay framework by implementing `CPTemplate` subclasses, such as [`CPPointOfInterestTemplate`](https://developer.apple.com/documentation/carplay/cppointofinteresttemplate) and [`CPListTemplate`](https://developer.apple.com/documentation/carplay/cplisttemplate). This sample's iOS app component provides a logging interface to help you understand the life cycle of a CarPlay app.

## Configure the Sample Code Project

CarPlay quick-ordering apps require a CarPlay quick-ordering entitlement. You can request the entitlement [here](https://developer.apple.com/contact/carplay). After Apple grants the entitlement:

1. Log in to your account on the Apple Developer website and create a new provisioning profile that includes the CarPlay quick ordering-app entitlement.

2. Import the newly created provisioning profile into Xcode.

3. Create an `Entitlements.plist` file in the project, if you don't have one already. 

4. Create a key for the CarPlay quick-ordering app entitlement as a Boolean. Make sure that the target project setting `CODE_SIGN_ENTITLEMENTS` is set to the path of the `Entitlements.plist` file. 

## Handle Communication with CarPlay

After a device connects to CarPlay and the sample app launches, it sets a root template to display content onscreen. The root template is set on the `CPInterfaceController` when the app connects to CarPlay. In this sample the root template is an instance of `CPTabBarTemplate` with a `CPPointOfInterestTemplate` as the template that initially displays. 

``` swift
func interfaceControllerDidConnect(_ interfaceController: CPInterfaceController, scene: CPTemplateApplicationScene) {
    MemoryLogger.shared.appendEvent("Connected to CarPlay window.")
    carplayInterfaceController = interfaceController
    carplayScene = scene
    carplayInterfaceController?.delegate = self
    sessionConfiguration = CPSessionConfiguration(delegate: self)
    locationManager.delegate = self
    requestLocation()
    setupMap()
}

func setupMap() {
    let pointOfInterestTemplate = CPPointOfInterestTemplate(
        title: "Hoagie Options",
        pointsOfInterest: [],
        selectedIndex: NSNotFound)
    pointOfInterestTemplate.pointOfInterestDelegate = self
    pointOfInterestTemplate.tabTitle = "Map"
    pointOfInterestTemplate.tabImage = UIImage(systemName: "car")!
    
    let tabTemplate = CPTabBarTemplate(templates: [pointOfInterestTemplate])
    
    carplayInterfaceController?.setRootTemplate(tabTemplate, animated: true, completion: { (done, error) in
        // Note: Ensure that 12 is the maximum POI locations that appear on the display.
        self.search(for: "Hoagies")
    })
}
```
[View in Source](x-source-tag://did_connect)

## Keep the Map in Focus

The sample uses [`func pointOfInterestTemplate(_ aTemplate: CPPointOfInterestTemplate, didChangeMapRegion region: MKCoordinateRegion)`](https://developer.apple.com/documentation/carplay/cppointofinteresttemplatedelegate/3626473-pointofinteresttemplate) to keep the map in focus. The data `CLLocationManager` provides for a given location can become outdated as a user is moving. This means the results need to be updated as the map region changes.

``` swift
extension TemplateManager: CPPointOfInterestTemplateDelegate {
    func pointOfInterestTemplate(_ aTemplate: CPPointOfInterestTemplate, didChangeMapRegion region: MKCoordinateRegion) {
        MemoryLogger.shared.appendEvent("Region Changed: \(region).")
        // In your app, you need to update your search results when this triggers.
        boundingRegion = region
        search(for: "hoagies")
    }
}
```
[View in Source](x-source-tag://focus)

Once a user selects an item, options to place an order and send the user to Maps for directions or call the point of interest show, depending on metadata availability.

``` swift
// Make ordering the primary button.
let button = CPTextButton(title: "Order", textStyle: .normal, handler: { (button) in
    MemoryLogger.shared.appendEvent("Order tapped \(place).")
    self.showOrderTemplate(place: place)
})
place.primaryButton = button
// Try directions or a phone number as the secondary button.
if let address = place.summary,
   let encodedAddress = address.addingPercentEncoding(withAllowedCharacters: CharacterSet.alphanumerics),
   let lon = place.location.placemark.location?.coordinate.longitude,
   let lat = place.location.placemark.location?.coordinate.latitude,
   let url = URL(string: "maps://?q=\(encodedAddress)&ll=\(lon),\(lat)") {
    place.secondaryButton = CPTextButton(title: "Directions", textStyle: .normal, handler: { (button) in
        MemoryLogger.shared.appendEvent("Opening Maps with \(address).")
        self.carplayScene?.open(url, options: nil, completionHandler: nil)
    })
} else if let phoneNumber = place.subtitle, let url = URL(string: "tel://" + phoneNumber.replacingOccurrences(of: " ", with: "")) {
    place.secondaryButton = CPTextButton(title: "Call", textStyle: .normal, handler: { (button) in
        MemoryLogger.shared.appendEvent("Calling \(phoneNumber).")
        self.carplayScene?.open(url, options: nil, completionHandler: nil)
    })
}
```
[View in Source](x-source-tag://push)

Because the sample relies on the user's location to provide relevant results, handle permission issues gracefully. The sample removes any presented view controllers and presents a message to the user that location is not available.

``` swift
func locationManagerDidChangeAuthorization(_ manager: CLLocationManager) {
    switch manager.authorizationStatus {
    case .denied, .restricted, .notDetermined:
        let alert = CPAlertTemplate(
            titleVariants: ["Please enable location services."],
            actions: [
                CPAlertAction(
                    title: "Ok",
                    style: .default,
                    handler: { [weak self] (action) in
                        MemoryLogger.shared.appendEvent("Location unavailable \(manager.authorizationStatus).")
                        self?.carplayInterfaceController?.setRootTemplate(
                            CPTabBarTemplate(templates: []), animated: false, completion: { (done, error) in
                                MemoryLogger.shared.appendEvent("Error setting root template.")
                            }
                        )
                    }
                )
            ])
        
        // Check for a presented template and dismiss it for this important message.
        if carplayInterfaceController?.presentedTemplate != nil {
            dismissAlertAndPopToRootTemplate {
                self.carplayInterfaceController?.presentTemplate(alert, animated: false, completion: { [weak self] (done, error) in
                    self?.handleError(error, prependedMessage: "Error presenting \(alert.classForCoder)")
                })
            }
        } else {
            carplayInterfaceController?.presentTemplate(alert, animated: false, completion: { [weak self] (done, error) in
                self?.handleError(error, prependedMessage: "Error presenting \(alert.classForCoder)")
            })
        }
    default:
        dismissAlertAndPopToRootTemplate {
            self.setupMap()
        }
        return
    }
}
```
[View in Source](x-source-tag://location)
